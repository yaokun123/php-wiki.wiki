# Mysql5.6之后的ddl不会锁表吗？

## 一、背景
dba的日常工作肯定有一项是ddl变更，ddl变更会锁表，这个可以说是dba心中永远的痛，特别是执行ddl变更，导致库上大量线程处于“Waiting for meta data lock”状态的时候。
因此mysql 5.6的online ddl特性是dba们最期待的新特性，这个特性解决了执行ddl锁表的问题，保证了在进行表变更时，不会堵塞线上业务读写，保障在变更时，库依然能正常对外提供访问。网上关于online ddl的文章很多，但涉及原理的很少，都是介绍语法之类的，本文将详细介绍online ddl的原理，知其然，更要知其所以然。

```
DDL（Data Definition Languages）语句：数据定义语言，这些语句定义了不同的数据段、数据库、表、列、索引等数据库对象的定义。
常用的语句关键字主要包括 create、drop、alter等。

DML（Data Manipulation Language）语句：数据操纵语句，用于添加、删除、更新和查询数据库记录，并检查数据完整性。
常用的语句关键字主要包括 insert、delete、udpate 和select 等。(增添改查）

DCL（Data Control Language）语句：数据控制语句，用于控制不同数据段直接的许可和访问级别的语句。这些语句定义了数据库、表、字段、用户的访问权限和安全级别。
主要的语句关键字包括 grant、revoke 等。
```

```
SELECT * FROM information_schema.INNODB_TRX;-- 命令是用来查看当前运行的所有事务：
select trx_state, trx_started, trx_mysql_thread_id, trx_query from information_schema.innodb_trx

SELECT * FROM information_schema.INNODB_LOCKS;-- 命令是用来查看当前出现的锁；

SELECT * FROM information_schema.INNODB_LOCK_WAITS;-- 命令是用来查看锁等待的对应关系；

在执行结果中可以看到是否有表锁等待或者死锁，如果有死锁发生，可以通过下面的命令来杀掉当前运行的事务：
KILL id ;   KILL 后面的数字指的是 trx_mysql_thread_id 值。
```

## 二、ddl实现方式
5.6 online ddl推出以前，执行ddl主要有两种方式copy方式和inplace方式，inplace方式又称为(fast index creation)。相对于copy方式，inplace方式不拷贝数据，因此较快。但是这种方式仅支持添加、删除索引两种方式，而且与copy方式一样需要全程锁表，实用性不是很强。下面以加索引为例，简单介绍这两种方式的实现流程

### 1、copy方式
(1).新建带索引的临时表
(2).锁原表，禁止DML，允许查询

### 2、inplace方式


## 原理

MySQL5.7以上的版本中，在执行创建或者删除的操作同时，将DML操作日志写入一个缓存中。待修改完成之后再重做到原表上，以保住数据的一致性。这个缓存大小由innodb_online_alter_log_max_size控制，默认为128MB，若用户更改表比较频繁，在线DML业务压力较大，则innodb_online_alter_log_max_size空间不能存放日志，会抛出错误，此时可以调大innodb_online_alter_log_max_size获得更多日志缓存空间解决问题 。



参考：
https://www.cnblogs.com/cchust/p/4639397.html