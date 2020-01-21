# 索引重命名 和 索引别名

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

## 四、索引别名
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

## 五、删除索引
```
DELETED indexName
```

## 六、关闭索引
```
POST indexName/_close
```