php 默认是打开output_buffering可以在php.ini文件中找到。

当执行echo,print的时候，输出并没有立即通过tcp传给客户端浏览器显示, 而是将数据写入php buffer。\
php output_buffering机制，意味在tcp buffer之前，建立了一新的队列，数据必须经过该队列。\
当一个php buffer写满的时候，脚本进程会将php buffer中的输出数据交给系统内核交由tcp传给浏览器显示。\
所以，数据会依次写到这几个地方echo/print -> php buffer -> tcp buffer -> browser buffer

当echo,print等输出用户数据的时候，输出数据都会写入到php output_buffering中，\
直到output_buffering写满，会将这些数据通过tcp传送给浏览器显示。\
你也可以通过 ob_start()手动激活php output_buffering机制，\
使得即便输出超过了1kb数据，也不真的把数据交给tcp传给浏览器，\
因为ob_start()将php buffer空间设置到了足够大 \
。只有直到脚本结束，或者调用ob_end_flush函数，才会把数据发送给客户端浏览器。

```
output_buffering = 4096
```

## 一、什么时候使用ob_flush?

ob_*系列函数, 是操作PHP本身的输出缓冲区。所以, ob_flush是刷新PHP自身的 **缓冲区**。

ob_flush() : 这个函数将送出缓冲区的内容（如果里边有内容的话）。如果想进一步处理缓冲区中的内容，必须在ob_flush()之前调用ob_get_contents() ，因为在调用ob_flush()之后缓冲区内容将被丢弃

## 二、什么时候使用flush?

flush(), 严格来讲, 这个只有在PHP做为apache的Module(handler或者filter)安装的时候, 才有实际作用. 它是刷新WebServer(可以认为特指apache)的缓冲区

flush() : 刷新PHP程序的缓冲，而不论PHP执行在何种情况下（CGI ，web服务器等等）。该函数将当前为止程序的所有输出发送到用户的浏览器。

但是从实际情况上来说，flush() 是刷新WebServer的缓冲区，而且只有apache的缓冲区会生效，使用nginx作为WebServer是不用生效的。

在没有开启缓存时，脚本输出的内容都在服务器端处于等待输出的状态 ，flush()可以将等待输出的内容立即发送到客户端。

开启缓存后，脚本输出的内容存入了输出缓存中 ，这时没有处于等待输出状态的内容，你直接使用flush()不会向客户端发出任何内容。而 ob_flush()的作用就是将本来存在输出缓存中的内容取出来，设置为等待输出状态，但不会直接发送到客户端 ，这时你就需要先使用 ob_flush()再使用flush()，客户端才能立即获得脚本的输出。

## 三、兼容方案

那么，下面介绍一种通用的写法，代码如下：

```
<?php

header('X-Accel-Buffering: no');//必须有

ob_start();//有没有都一样


for($j = 1; $j <= 6; $j++) {
    echo $j . '****';
    echo ob_get_clean();
    flush();
    sleep(1);


```


> 还有一种做法就是修改nginx配，缓存关了。影响较大

```
    #gzip  on;
    proxy_buffering off;
    fastcgi_keep_conn on;

之后就可以直接使用ob_flush();flush();
For($j = 1; $j <= 6; $j++) {
    echo $j . '*';
    ob_flush();
    flush();
    sleep(1);
}
```


https://blog.csdn.net/superhosts/article/details/42292053

https://blog.csdn.net/fengloveyun/article/details/40588381