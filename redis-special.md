# redis特殊功能

## 一、慢查询
1. 生命周期

![](https://github.com/yaokun123/images/blob/master/github/redis/redis-lifecycle.png)

两点说明：
```
（1）、慢查询发生在第三阶段
（2）、客户端超时不一定慢查询，但慢查询是客户端超时的一个因素。
```

2. 两个配置
```
（1）、slowlog-max-len
 先进先出的队列、固定长度、保存在内存内
（2）、slowlog-log-slower-than
满查询阀值（单位：微妙）、slowlog-log-slower-than=0记录所有命令、slowlog-log-slower-than<0不记录所有命令

默认值：
config get slowlog-max-len = 128
config get slowlog-log-slower-than = 10000
修改配置文件重启
动态配置：
config set slowlog-max-len 1000
config set slowlog-log-slower-than 1000
```

3. 三个命令
```
slowlog get [n]    //获取慢查询队列
slowlog len        //获取满查询队列长度
slowlog reset      //清空慢查询队列
```

## 二、pipeline

## 三、发布订阅

## 四、bitmap

## 五、hyperloglog

## 六、geo