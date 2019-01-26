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
4、启动服务
server.listen(8080,function(){
    console.log('服务器启动了，请访问：localhost:8080');
})
```

## 二、通过服务器端设置响应报文头来解决乱码问题
```
var http = require('http');
var server = http.createServer();
server.on('request',function(request,response){

    //解决乱码的思路：服务器通过设置 http 响应报文头，告诉浏览器使用相应的编码来解析网页
    response.setHrader('Content-Type','text/plain;charset=utf-8');

    response.write('Hello World!!!你好世界！');//此时中文会有乱码问题
    response.end();
}
server.listen(8080,function(){
    console.log('服务器启动了，请访问：localhost:8080');
})
```

## 三、通过设置http响应报文头来解决浏览器显示html的问题
```
var http = require('http');
var server = http.createServer();
server.on('request',function(request,response){

    //解决乱码的思路：服务器通过设置 http 响应报文头，告诉浏览器
    response.setHrader('Content-Type','text/html;charset=utf-8');

    response.write('<h1>Hello World!!!你好世界！</h1>');
    response.end();
}
server.listen(8080,function(){
    console.log('服务器启动了，请访问：localhost:8080');
})
```

## 四、构建http服务程序 - 根据不同请求做出不同响应
```
var http = require('http');
var server = http.createServer();
server.on('request',function(request,response){
    //request.url可以获取用户请求路径,根据不同的请求路径服务器做出不同的响应
    console.log(request.url);
    if(request.url=='/' || request.url=='/index'){
          res.end('Hello Index!');
    }else if(request.url=='/login'){
        res.end('Hello Login');
    }else if(request.url == '/register'){
        res.end('Hello Register!');
    }else{
        response.end('404,not Found!');
    }
}
server.listen(8080,function(){
    console.log('服务器启动了，请访问：localhost:8080');
})
```

## 五、根据用户不同请求-读取不同html文件、图片
```
var http = require('http');
var path = require('path');
var fs = require('fs');
var server = http.createServer();
server.on('request',function(request,response){
    if(request.url=='/' || request.url=='/index'){
        fs.readFile(path.join(__diename,'htmls','index.html'),function(err,data){
            if(err,data){
                throw err;
            }
            response.end(data);
        })
    }else if(request.url=='/images/index.png'){
        fs.readFile(path.join(__diename,'images','index.png'),function(err,data){
            if(err,data){
                throw err;
            }
            response.setHeader('Content-Type','image/png');//带图片的
            response.end(data);
        })
    }else if(request.url == '/css/index.css'){
         fs.readFile(path.join(__diename,'css','index.css'),function(err,data){
            if(err,data){
                throw err;
            }
            response.setHeader('Content-Type','text/css');//带css的
            response.end(data);
        })
    }else{
        //...
    }
}
server.listen(8080,function(){
    console.log('服务器启动了，请访问：localhost:8080');
})
```