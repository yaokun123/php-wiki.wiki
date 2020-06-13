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