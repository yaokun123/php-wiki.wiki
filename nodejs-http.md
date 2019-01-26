# HTTP

## 一、通过http模块构建一个简单的http服务程序
```
步骤：
1、加载http模块
var http = require('http');
2、创建http服务
var server = http.createServer();
3、监听用户的请求时间（require事件）
server.on('request',function(request,response){
    //request 对象包含了用户请求报文中的的所有内容，通过request对象可以获取所有用户提交过来的数据。
    //response 对象用来向用户响应一些数据，当服务器要向客户端响应数据的时候必须使用response对象。
    //有了request 和 response 对象，就既可以获取用户提交的数据，也可以向用户响应数据了。

    //body
    response.write('Hello World!!!');

    //对于每一个请求，服务器必须结束响应，否则客户端（浏览器）会一直等待服务器响应结束。
    response.end();
})
```

## 二、通过服务器端设置响应报文头来解决乱码问题
```
var http = require('http');
var server = http.createServer();
server.on('request',function(request,response){
    response.write('Hello World!!!');
    response.end();
}
```