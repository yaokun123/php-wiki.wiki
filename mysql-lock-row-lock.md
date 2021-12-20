# 间隙锁在可重复读隔离级别下才有效

## 一、加锁规则

总结为两个“原则”、两个“优化”和一个“bug”

> 原则1：加锁的基本单位是next-key lock,前开后闭区间；

> 原则2：查找过程中访问到的对象都会加锁；

> 优化1：索引上的等值查询，给唯一索引加锁的时候，next-key lock 退化为行锁；

> 优化2：索引上的等值查询，向右遍历时且最后一个值不满足等值条件的时候，nextkeylock 退化为间隙锁；

> 一个bug:唯一索引上的范围查询会访问到不满足条件的第一个值为止;

以表t为例
```
CREATE TABLE `t` (
 `id` int(11) NOT NULL,
 `c` int(11) NOT NULL,
 `d` int(11) NOT NULL,
 PRIMARY KEY (`id`),
 KEY `c` (`c`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

## 二、案例一：等值查询间隙锁

|  sessionA  | sessionB  | sessionC  |
|  ----  | ----  | ----  |
| begin;<br>update t set d=d+1 where id=7;  |  |  |
|   | insert into t values(8,8,8);<br>(blocked) |  |
|   |  | update t set d=d+1 where id=10;<br>(Query OK) |