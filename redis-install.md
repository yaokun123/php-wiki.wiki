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
################################## INCLUDES ###################################

# Include one or more other config files here.  This is useful if you
# have a standard template that goes to all Redis servers but also need
# to customize a few per-server settings.  Include files can include
# other files, so use this wisely.
#
# Notice option "include" won't be rewritten by command "CONFIG REWRITE"
# from admin or Redis Sentinel. Since Redis always uses the last processed
# line as value of a configuration directive, you'd better put includes
# at the beginning of this file to avoid overwriting config change at runtime.
#
# If instead you are interested in using includes to override configuration
# options, it is better to use include as the last line.
#
# include /path/to/local.conf
# include /path/to/other.conf
#有一个标准的模板，适用于所有Redis服务器，但也需要为每个服务器定制一些设置。可以包含配置文件



```