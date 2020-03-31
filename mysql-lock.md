# mysql的锁机制

## 一、读锁与写锁
* 读锁：共享锁、Shared Locks、S锁
* 写锁：排他锁、Exclusive Locks、X锁
* select：不加锁


name | X锁 |  S锁  
-|-|-
X锁 | 冲突 | 冲突 |
S锁 | 冲突 | 不冲突 |

## 二、读操作
对于普通的select语句。innodb不会加任何锁

### select ... lock in share mode
将查找到的数据加上一个s锁，允许其他事务继续获取这些记录的s锁，不能获取这些记录的x锁（会阻塞）

使用场景：读取数据后，其他事务不能修改，但是自己也不一定能修改，因为其他事务也可以使用select ... lock in share mode继续加读锁。

### select ... for update
将查找到的数据加上一个X锁，不允许其他事务获取这些记录的X锁和S锁

使用场景：读取数据后，其他事务既不能写，也不能加读锁，那么就导致只有自己可以修改数据。