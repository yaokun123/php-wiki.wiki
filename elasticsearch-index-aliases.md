* 1、获取所有别名
```
GET _cat/aliases?v
```

* 2、查看别名
```
GET company_new_index/_alias

查看company_new_index索引的别名
```

* 3、设置别名
```
PUT /company_new_index/_alias/company_es

将company_new_index的别名设置为company_es
```

* 4、删除别名
```
DELETE /company_new/_alias/company_es

将company_new的别名company_es删除
```


## 索引别名
```
为test创建索引别名testnew
PUT /test/_alias/testnew

检测这个别名指向哪个索引
GET /*/_alias/testnew

检测哪些别名指向这个索引
GET /test/_alias/*

删除这个索引别名
DELETED /test/_alias/testnew
```
