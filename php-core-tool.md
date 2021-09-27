# php内核分析-源码分析的环境和工具

## 一、工具清单

* PHP7.0.12
* GDB/LLDB
* CLion

## 二、源码下载及安装

* 2.1、第一步：下载源码：

https://github.com/php/php-src

* 2.2、第二步：编译：

如何编译PHP请查阅官方文档
编译的时候请添加–debug=1的参数，这样才能更好的调试代码，不加的话，很多地方打断点无效，应该是被编译器优化掉了。

```
$ wget http://php.net/distributions/php-7.0.12.tar.gz
$ tar zxvf php-7.0.12.tar.gz
$ cd php-7.0.12/
$ ./configure --prefix=/usr/local/php7 --enable-debug --enable-fpm    # 开启debug、fpm模式
$ make && sudo make install
```

## 三、GDB的安装与调试

mac下的gdb不好用，用lldb
如果在linux下调试代码，请使用gdb

使用教程如下：
https://linuxtools-rst.readthedocs.io/zh_CN/latest/tool/gdb.html

php为了方便gdb调试，专门给gdb写了一些便捷的方法，执行gdb的时候source一下就行。
文件是：https://github.com/he1016060110/php-src/blob/master/.gdbinit


参考：

https://www.cnblogs.com/pingyeaa/p/9547595.html

https://zhuanlan.zhihu.com/p/78454124