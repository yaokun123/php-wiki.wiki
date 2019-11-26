# 索引重命名

## 一、直接复制索引到新的索引名称
```
POST localhost:9200/indexName/typeName/_reindex
{
    "source":{
        "index":"indexName"
    },
    "dest":{
        "index":"newIndexName"
    }
}
```