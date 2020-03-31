# mysql的锁机制

## 一、读锁与写锁
* 读锁：共享锁、Shared Locks、S锁
* 写锁：排他锁、Exclusive Locks、X锁
* select：不加锁


name | X锁 |  S锁  
-|-|-
X锁 | 冲突 | 冲突 |
S锁 | 冲突 | 不冲突 |