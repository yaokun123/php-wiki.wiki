# Mysql页大小-innodb

## 一、查看mysql的innodb引擎一页有多大
```
show global status like 'innodb_page_size';
```

![](https://github.com/yaokun123/images/blob/master/github/mysql/innodb_page_size.png)

可以看出innodb默认的一页大小为16384B=16384/1024=16kb。