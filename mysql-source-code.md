## 一、如何使用clion 调试 mysql源码

https://www.jianshu.com/p/fd9beb91ad66

clion -> Preferences -> Build,Execution,Deployment -> CMake options配置如下：
```
-DWITH_DEBUG=1
-DDOWNLOAD_BOOST=1
-DDOWNLOAD_BOOST_TIMEOUT=60000
-DWITH_BOOST=/usr/local/Cellar/boost
-DWITH_SSL=/usr/local/opt/openssl@1.1      # openssl路径一定要设置正确，要求openssl版本大于1.1.1
```

## 二、找到mysqld,并配置Program arguments
```
--basedir=/Users/yaokun/mysql-private/mysql_output/mysql5.7/mysql
--datadir=/Users/yaokun/mysql-private/mysql_output/mysql5.7/data
--initialize-insecure
```

## 三、运行mysqld
修改mysqld的Program arguments配置

删除最后一行，保留之前的配置即可
```
--basedir=/Users/yaokun/mysql-private/mysql_output/mysql5.7/mysql
--datadir=/Users/yaokun/mysql-private/mysql_output/mysql5.7/data
```