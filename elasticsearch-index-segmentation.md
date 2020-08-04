* 1、查看分词
```
POST company_new_index/_analyze
{
  "analyzer": "ik_smart",
  "text": "上海凭安征信服务有限公司"
}

//ik_max_word
//ik_smart
```

