# Electron开发环境搭建

## 一、Windows下安装Node.js

```
Node.js 是一个基于 Chrome V8 引擎的 JavaScript 运行环境。什么事情驱动、非阻塞式I/O，适合高并发应用使用。
```

安装后，可以使用下面两个命令进行检测
```
npm -v

node -v
```

## 二、安装Electron

```
npm install electron --save-dev
```

然后就是耐心的等待，这个等待时间还是比较长的，等待全部完成后，可以使用下面两个命令进行检验。

如果安装成功，这两个命令都可以出现版本
```
npx electron -v

./node_modules/.bin/electron -v
```


如果你还不放心，你可以直接在命令行启动一下Electron，如果能顺利启动，并出现这个图，说明你安装成功了。
```
//启动命令
./node_modules/.bin/electron
```

![](https://github.com/yaokun123/images/blob/master/github/electron/electron-install-success.png?raw=true)
