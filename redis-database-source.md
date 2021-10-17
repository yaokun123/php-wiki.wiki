# redis的数据库源码详解

server.h

```
typedef struct redisDb {
    dict *dict;                 /* The keyspace for this DB 数据库的键空间，键值对都存放在这里。*/
    dict *expires;              /* Timeout of keys with a timeout set 设置了过期时间的key集合*/
    dict *blocking_keys;        /* Keys with clients waiting for data (BLPOP) 客户端阻塞等待的key集合(BLPOP)*/
    dict *ready_keys;           /* Blocked keys that received a PUSH 已就绪的阻塞key集合（PUSH）*/
    dict *watched_keys;         /* WATCHED keys for MULTI/EXEC CAS 在事务中监控受监控的key集合*/
    int id;                     /* Database ID 数据库ID*/
    long long avg_ttl;          /* Average TTL, just for stats 平均ttl*/
} redisDb;
```