## 一、如何使用clion 调试 mysql源码

https://www.jianshu.com/p/fd9beb91ad66

clion -> Preferences -> Build,Execution,Deployment -> CMake options配置如下：
```
-DCMAKE_INSTALL_PREFIX=/Users/yaokun/mysql-private/mysql
-DMYSQL_DATADIR=/Users/yaokun/mysql-private/data
-DSYSCONFDIR=/Users/yaokun/mysql-private/mysql
-DMYSQL_UNIX_ADDR=/Users/yaokun/mysql-private/mysql/mysql.sock



-DWITH_DEBUG=1
-DDOWNLOAD_BOOST=1
-DDOWNLOAD_BOOST_TIMEOUT=60000
-DWITH_BOOST=/usr/local/Cellar/boost
-DWITH_SSL=/usr/local/opt/openssl@1.1      # openssl路径一定要设置正确，要求openssl版本大于1.1.1
```