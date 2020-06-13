## 一、Electron是什么？

* 1、Electron是由github开发的开源框架
* 2、允许开发者使用web技术构建跨平台的桌面应用

```
Electron = Chromium + Node.js + Native API
```

* Chromium：为Electron提供了强大的UI能力，可以不考虑兼容性的情况下，利用强大的Web生态来开发界面。

* Node.js ：让Electron有了底层的操作能力，比如文件的读写，甚至是集成C++等等操作，并可以使用大量开源的npm包来完成开发需求。

* Native API ： Native API让Electron有了跨平台和桌面端的原生能力，比如说它有统一的原生界面，窗口、托盘这些。

通过三者的巧妙组合，我们开发应用变的十分高效。

![](https://github.com/yaokun123/images/blob/master/github/electron/Electron.png?raw=true)

## 二、什么时候使用Electron
1、公司没有专门的桌面应用开发者，而需要前端兼顾来进行开发时，用Electron就是一个不错的选择

2、一个应用同时开发Web端和桌面端的时候，那使用Electron来进行开发就对了。

3、开发一些效率工具，比如说我们的VSCode，比如说一些API类的工具，用Electron都是不错的选择。


## 三、有哪些著名应用是用Electron开发的

1、VSCode ： 程序员最常用的开发者工具

2、Atom : 是Github开发的文本编辑器，我想大部分的前端程序员都应该使用过。

3、slack ： 聊天群组 + 大规模工具集成 + 文件整合 + 搜索的一个工具。就是把很多你常用的工具整合到了一起。

4、wordPress ： 基于PHP开发的Blog搭建工具，新版本使用了Electron.
