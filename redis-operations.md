# redis 运维常用命令

>time #查看时间戳与微妙数

>dbsize #查看当前数据库中key数量

>bgrewriteaof #后台进程重写aof

>bgsave #后台保存rdb快照

>save #保存rdb快照

>lastsave #上次保存时间

>flashall #清空所有的db

>flashdb #清空当前db

>shutdown[""|save|nosave] #断开连接，关闭服务器

>slowlog #显示慢查询

>info #显示服务器信息

>config get #获取配置信息

>config set #设置配置信息

>monitor #打开控制台

>sync #主从同步

>client list #客户端列表

>client kill #关闭某个客户端

>client setname #为客户端设置名字

>client getname #获取客户端名字