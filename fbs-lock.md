## 分布式锁

## 1、mysql(不推荐使用)
```
select * from table where id=xxx for update;
```

## 2、redis
> 1、最简单的实现
```
setnx del
```

> 2、如何避免死锁问题
```

```

> 3、锁被别人释放怎么办？

> 4、锁过期时间不好评估怎么办？

## 3、Zookeeper