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

################################## MODULES #####################################

# Load modules at startup. If the server is not able to load modules
# it will abort. It is possible to use multiple loadmodule directives.
#
# loadmodule /path/to/my_module.so
# loadmodule /path/to/other_module.so

protected-mode yes    #保护模式，只允许本机连接

bind 127.0.0.1 ::1    #绑定的主机地址,你可以绑定单一接口，如果没有绑定，所有接口都会监听到来的连接
port 6379    #指定Redis监听端口，默认端口为6379,如果指定0端口，表示Redis不监听TCP连接

tcp-backlog 511

timeout 0    #当客户端闲置多长时间后关闭连接，如果指定为0，表示关闭该功能

tcp-keepalive 300

daemonize yes    #Redis默认不是以守护进程的方式运行，可以通过该配置项修改，使用yes启用守护进程
                 #启用守护进程后，Redis会把pid写到一个pidfile中
pidfile /var/run/redis_6379.pid    #pid的文件

supervised no

loglevel notice    #指定日志记录级别，Redis总共支持四个级别：debug、verbose、notice、warning
logfile ""    #日志记录方式，默认为标准输出，如果配置为redis为守护进程方式运行，而这里又配置为标准输出，则日志将会发送给/dev/null

# To enable logging to the system logger, just set 'syslog-enabled' to yes,
# and optionally update the other syslog parameters to suit your needs.
# syslog-enabled no

# Specify the syslog identity.
# syslog-ident redis

# Specify the syslog facility. Must be USER or between LOCAL0-LOCAL7.
# syslog-facility local0

databases 16    #设置数据库的数量

always-show-logo yes

save 900 1    #900秒（15分钟）内有1个更改
save 300 10    #300秒（5分钟）内有10个更改
save 60 10000    #60秒内有10000个更改
#指定在多长时间内，有多少次更新操作，就将数据同步到数据文件，可以多个条件配合
#满足以上条件将会同步数据:

stop-writes-on-bgsave-error yes

rdbcompression yes    #指定存储至本地数据库时是否压缩数据，默认为yes，Redis采用LZF压缩，
                      #如果为了节省CPU时间，可以关闭该选项，但会导致数据库文件变的巨大
rdbchecksum yes    #

dbfilename dump.rdb    #指定本地数据库文件名，默认值为dump.rdb
dir /usr/local/var/db/redis/    #指定本地数据库存放目录，文件名由上一个dbfilename配置项指定
                                #注意，这里只能指定一个目录，不能指定文件名



################################# REPLICATION #################################
主从复制。使用slaveof从 Redis服务器复制一个Redis实例。注意，该配置仅限于当前slave有效
设置当本机为slav服务时，设置master服务的ip地址及端口，在Redis启动时，它会自动从master进行数据同步
# slaveof <masterip> <masterport>

# 当master服务设置了密码保护时，slav服务连接master的密码
# masterauth <master-password>

slave-serve-stale-data yes

slave-read-only yes    #从节点只读

repl-diskless-sync no

repl-diskless-sync-delay 5

# repl-ping-slave-period 10

# repl-timeout 60

repl-disable-tcp-nodelay no

# repl-backlog-size 1mb

# repl-backlog-ttl 3600

slave-priority 100

# min-slaves-to-write 3
# min-slaves-max-lag 10





################################## SECURITY ###################################
设置Redis连接密码，如果配置了连接密码，客户端在连接Redis时需要通过auth <password>命令提供密码，默认关闭

# requirepass foobared



################################### CLIENTS ####################################
# 设置同一时间最大客户端连接数，默认无限制，Redis可以同时打开的客户端连接数为Redis进程可以打开的最大文件描述符数，
# 如果设置maxclients 0，表示不作限制。当客户端连接数到达限制时，Redis会关闭新的连接并向客户端返回max Number of clients reached错误信息
# maxclients 10000



############################## MEMORY MANAGEMENT ################################
# 指定Redis最大内存限制，Redis在启动时会把数据加载到内存中，达到最大内存后，Redis会先尝试清除已到期或即将到期的Key
# 当此方法处理后，仍然到达最大内存设置，将无法再进行写入操作，但仍然可以进行读取操作。
# Redis新的vm机制，会把Key存放内存，Value会存放在swap区
# maxmemory <bytes>
# maxmemory-policy noeviction
# maxmemory-samples 5



############################# LAZY FREEING ####################################
lazyfree-lazy-eviction no
lazyfree-lazy-expire no
lazyfree-lazy-server-del no
slave-lazy-flush no



############################## APPEND ONLY MODE ###############################
# 指定是否在每次更新操作后进行日志记录，Redis在默认情况下是异步的把数据写入磁盘，如果不开启，可能会在断电时导致一段时间内的数据丢失。
# 因为redis本身同步数据文件是按上面save条件来同步的，所以有的数据会在一段时间内只存在于内存中。
appendonly no    #是否开启
appendfilename "appendonly.aof"    #指定更新日志文件名
# appendfsync always    # 指定更新日志条件共有3个可选值
                        # no:表示等操作系统进行数据缓存同步到磁盘（快）
                        # always:表示每次更新操作后手动调用fsync()将数据写到磁盘（慢，安全）
                        # everysec:表示每秒同步一次（折衷，默认值）
appendfsync everysec
# appendfsync no
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
aof-load-truncated yes
aof-use-rdb-preamble no




################################ LUA SCRIPTING  ###############################
lua-time-limit 5000




################################ REDIS CLUSTER  ###############################
# cluster-enabled yes
# cluster-config-file nodes-6379.conf
# cluster-node-timeout 15000
# cluster-slave-validity-factor 10
# cluster-migration-barrier 1
# cluster-require-full-coverage yes
# cluster-slave-no-failover no



########################## CLUSTER DOCKER/NAT support  ########################
# cluster-announce-ip 10.1.1.5
# cluster-announce-port 6379
# cluster-announce-bus-port 6380



################################## SLOW LOG ###################################
slowlog-log-slower-than 10000
slowlog-max-len 128




################################ LATENCY MONITOR ##############################
latency-monitor-threshold 0





############################# EVENT NOTIFICATION ##############################
notify-keyspace-events ""





############################### ADVANCED CONFIG ###############################
hash-max-ziplist-entries 512
hash-max-ziplist-value 64
list-max-ziplist-size -2
list-compress-depth 0
set-max-intset-entries 512
zset-max-ziplist-entries 128
zset-max-ziplist-value 64
hll-sparse-max-bytes 3000
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit slave 256mb 64mb 60
client-output-buffer-limit pubsub 32mb 8mb 60
# client-query-buffer-limit 1gb
# proto-max-bulk-len 512mb
hz 10
aof-rewrite-incremental-fsync yes

```