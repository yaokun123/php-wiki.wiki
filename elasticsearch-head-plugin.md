# elasticsearch-head插件

讲完es的安装之后，再介绍一下elasticsearch-head插件

elasticsearch-head提供一套简洁的web界面，让你更好的操作数据。kibana的功能更加丰富。

## 一、安装nodejs
安装elasticsearch-head插件需要nodejs支持
```
具体安装可自行百度
brew install nodejs

安装之后可以用一下命令查看你的node版本
node -v
```

## 二、下载elastichsearch-head插件
```
去github上搜索elasticsearch-head然后下载即可

下载之后解压

进入解压之后的目录，执行npm install命令
```

## 三、启动elasticsearch-head插件
```
npm run start
```
elasticsearch-head插件的默认端口是9100，现在可以去浏览器地址栏输入http://localhost:9100试试咯

## 四、连接elasticsearch的问题
```
elasticsearch服务与elasticsearch-head之间可能存在跨域，修改elasticsearch配置即可，
在elastichsearch.yml中添加如下命名即可：

#allow origin
http.cors.enabled: true
http.cors.allow-origin: "*"
```
重启elasticsearch看看能不能连接上吧。