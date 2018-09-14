# redis的安装配置

先介绍mac的安装方法

## 一、安装（首先你要先安装brew工具）
```
brew install redis
```

然后在终端的末尾你会发现如下：
```
if you don't want/need a background service you can just run:
  redis-server /usr/local/etc/redis.conf
```

貌似redis不会自动加载配置文件，这句话就是提示你，你可以指定redis读取的配置文件
redis默认是不会后台运行的，所以当你指定这个配置文件时候，就要去里面找一下daemonize将其改为yes
```
daemonize yes
```

然后就可以运行
```
redis-server /usr/local/etc/redis.conf
```
这样你的redis就完美的运行起来了。


## 二、redis的配置
上面只介绍了redis的一个后台运行的配置，下面将详细分析redis的配置文件

```

```