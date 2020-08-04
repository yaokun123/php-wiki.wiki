* 1、查询所有文档
```
GET company_new/_search
{
  "query": {
    "match_all": {}
  }
}
```

* 2、根据关键词查询
```
GET company_new_index/_search
{
  "query": {
    "match": {
      "companyNameStr": "莒县名海水产品销售部"
    }
  }
}
```

* 3、根据_id查询
```
GET company_new_index/_doc/b017c844f7ffeb9d181732bb6a39b501
```