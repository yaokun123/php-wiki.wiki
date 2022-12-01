## 官网导读
http://hadoop.apache.org/docs/r2.6.5/ -> [Single Node Setup]
```
支持最好的平台：GNU/Linux
依赖的软件:java,ssh
部署模式:
    Local (Standalone) Mode
    Pseudo-Distributed Mode（伪分布式）
    Fully-Distributed Mode（完全分布式）
```

## 一、基础设施
操作系统、环境、网络、必须软件
```
1、设置IP及主机名
2、关闭防火墙&selinux
3、设置hosts映射
4、时间同步
5、安装jdk（hadoop进程所依赖环境）
6、设置SSH免秘钥（统一连接主机执行命令）
```

## 二、部署配置
```
伪分布式: (单一节点)
1、部署路径
2、配置文件
    hadoop-env.sh                    host          NN       SNN       DN
    core-site.xml                    node1         *         *         *
    hdfs-site.xml
    slaves

完全分布式: (四节点)
1、部署路径
2、配置文件
    hadoop-env.sh
    core-site.xml
    hdfs-site.xml
    slaves
3、分发配置
host          NN       SNN       DN
node1          *
node2                   *         *
node3                             *
node4                             *
```

## 三、初始化运行
```
1、格式化  bin/hdfs namenode -format
2、启动角色进程  sbin/start-dfs.sh
```

## 四、命令行使用
```
1、基础文件系统操作
2、datanode的block理论知识验证
3、namenode元数据持久化验证
```

## 五、HDFS的默认权限
```
HDFS权限系统：类Unix的权限管理：rwx
HDFS用户系统：默认宿主机用户系统
可集成Kerberos、LDAP等
HDFS超级用户：运行name node进程的用户
```