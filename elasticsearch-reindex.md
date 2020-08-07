# es索引复制-reindex

## 一、概述
```
1、Reindex要求为源索引中的所有文档启用_source
2、Reindex不尝试设置目标索引。它不会复制源索引的设置。您应该在运行_reindex操作之前设置目标索引，
包括设置映射、碎片计数、副本等。
```

## 二、直接复制索引到新的索引名称
```
POST localhost:9200/_reindex
{
    "source":{
        "index":"indexName"
    },
    "dest":{
        "index":"newIndexName"
    }
}
```

## 三、查询复制索引到新的索引名称
```
POST localhost:9200/_reindex
{
    "source":{
        "index":"indexName",
        "type":"typeName",
        "query":{
            "term":{
                "user":"kimchy"
            }
        }
    },
    "dest":{
        "index":"newIndexName"
    }
}
```


