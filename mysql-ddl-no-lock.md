# Mysql5.6之后的ddl不会锁表吗？

## 一、几个命令
```
SELECT * FROM information_schema.INNODB_TRX;-- 命令是用来查看当前运行的所有事务：
select trx_state, trx_started, trx_mysql_thread_id, trx_query from information_schema.innodb_trx

SELECT * FROM information_schema.INNODB_LOCKS;-- 命令是用来查看当前出现的锁；

SELECT * FROM information_schema.INNODB_LOCK_WAITS;-- 命令是用来查看锁等待的对应关系；

在执行结果中可以看到是否有表锁等待或者死锁，如果有死锁发生，可以通过下面的命令来杀掉当前运行的事务：
KILL id ;   KILL 后面的数字指的是 trx_mysql_thread_id 值。
```


## 原理

MySQL5.7以上的版本中，在执行创建或者删除的操作同时，将DML操作日志写入一个缓存中。待修改完成之后再重做到原表上，以保住数据的一致性。这个缓存大小由innodb_online_alter_log_max_size控制，默认为128MB，若用户更改表比较频繁，在线DML业务压力较大，则innodb_online_alter_log_max_size空间不能存放日志，会抛出错误，此时可以调大innodb_online_alter_log_max_size获得更多日志缓存空间解决问题 。