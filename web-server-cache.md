# Web服务器缓存

## 一、URL映射
对于任何的web服务器，当我们向他发送一个http请求后，它要做的主要工作就是解析URL，然后完成从URL到实际内容或资源的映射。这里所说的映射是一个抽象概念，实际上就是服务器处理请求并生成响应内容的过程，而这里之所以说“映射”，是希望从URL的角度来看服务器的处理过程。

URL映射的过程获取你并不陌生，比如我们请求以下URL：
```
http://highperfweb.com/book/index.html
```

这时候wen服务器也许会将它定位到以下文件路径
```
/data/www/book/index.html
```

你一定看出来了，web服务器为这个站点设置的根目录是/data/www，没错，看起来很简单，web服务器只需要读取这个文件的内容即可，这就是最终要传送给用户的内容了，这部分的开销主要在磁盘I/O操作。

等等，一定是这样吗？假如我们使用了URL Rewrite（地址重写）技术，比如apache的mod_rewrite，那么以上URL完全有可能重写到另一个文件路径中，比如我们Rewrite规则使URL发生了如下重写
```
/book/index.html -> /pages/book/index.html
```

经过内部重写，现在Web服务器需要访问的文件变成了：
```
/data/www/pages/book/index.html
```

这还不算什么，我决定将它重写到一个动态内容中，规则产生的结果如下：
```
/book/index.html -> /reader.php?book=index
```

这种重写很常见，他让URL变得跟更加优雅，富有观赏性，同时有利于搜索引擎的收录，与此同时，这使得Web服务器从原本读取静态文件，变成了生成动态内容，增加了不少开销。

URL映射也许还没有结束，假如Web服务器作为反向代理(Reverse Proxy)将请求转发给了后端其他服务器，还会发生以下重写：
```
/reader.php?book=index -> http://backend/reader.php?book=index
```
这样以来又增加了一定的网络I/O开销。

在实际情况中，URL映射的过程可能还需要经历更多的环节，比如SSI模式下对于内容的通读。如果我们不看过程，只关注URL和最终的响应内容，则它们的确就像一系列的对应关系。

## 二、缓存响应内容
你也许想到了