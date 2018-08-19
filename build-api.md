# web api的设计与开发

## 一、什么是Web api
API是Application Programming Interface的缩写。web api是使用了http协议，所以需要通过URI信息来指
定端点，从而获取相应的数据。

## 二、端点的设计与请求的形式
在web api的语境中，端点是指用于访问api的uri。端点的形式是uri，要探讨什么是优秀的uri设计，有一个非常重要的原则：

_**容易记忆，URI包含的功能一目了然**_
```
1、短小便于输入的URI
2、人可以读懂的URI
3、没有大小写混用的URI（一般标准的做法是全部使用小写）
4、修改方便的URI
5、不会暴露服务器端架构的URI
6、规则统一的URI
```
