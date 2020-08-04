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