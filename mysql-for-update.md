# mysql for update使用说明

```
select param_value into current_biz_company_id from tb_company_param where param_name = 'tb_biz_company.index.id' for update;
```
这条select语句后面跟了for update\
那么for update 是干毛用的呢？\
其实，这是一个上锁用的。 上的是一个排它锁,也就是说,其他的事务是可以读取的。但是不能写入或者更新。

> 相当于锁表了

