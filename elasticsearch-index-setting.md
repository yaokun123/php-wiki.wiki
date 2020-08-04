* 1、修改集群只读
```
PUT _settings
{
  "index":{
    "blocks":{
      "read_only_allow_delete":"false"
    }
  }
}
```

* 2、修改某个索引的最大搜索返回条数
```
PUT company_new_index/_settings
{
  "index":{
    "max_result_window":30000
  }
}
```

* 3、获取某个索引的设置信息
```
GET company_new_index/_settings
```

