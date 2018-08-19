# es的安装

## 一、获取es的安装包
注意：es的运行是需要java环境的支持，所以还没有安装java环境的小伙伴，可以自行百度安装！！！
```
https://www.elastic.co/cn/downloads/elasticsearch
```

## 二、解压
```
tar -zxvf elasticsearch-6.1.1.tar.gz
```
版本号可根据自己的需要下载，解压时亦然。

## 三、启动es
```
cd elasticsearch-6.1.1/bin
./elasticsearch
```
如果需要后台运行，加上-d参数就可以了。

怎么样？es的安装是不是很简单