
> 1、查看表占用的磁盘空间

```
SELECT TABLE_SCHEMA,TABLE_NAME ,CONCAT(ROUND((DATA_LENGTH/1024/1024/1024),2),'G') FROM `TABLES` order by DATA_LENGTH desc
```

> 2、查看系统参数

```
show variables like ‘%xxxx%’;
```

> 3、查看系统状态

```
show status like ‘%xxxx%’;
```

