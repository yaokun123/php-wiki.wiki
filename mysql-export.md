## 1、查询转储文件
```
SELECT * from jc_archives where senddate>UNIX_TIMESTAMP('2014-9-1' ) into outfile 'D://mysqltmp/1.sql';
```

## 2、根据文件导入
```
load data local infile "D://mysqltmp/1.sql" into table archives character set utf8;
```