#　Cardinality Aggregation基数聚合

计算不同值的近似计数的单值度量聚合。值可以从文档中的特定字段提取，也可以由脚本生成。假设您正在索引商店销售额，并希望计算与查询匹配的已销售产品的惟一数量。
```
POST /sales/_search?size=0
{
    "aggs" : {
        "type_count" : {
            "cardinality" : {
                "field" : "type"
            }
        }
    }
}

--------------------------返回------------------------------------
{
    ...
    "aggregations" : {
        "type_count" : {
            "value" : 3
        }
    }
}
```

> Precision control精确控制
此聚合还支持precision_threshold选项。

precision_threshold选项允许用内存交换准确性，并定义了一个惟一的计数，低于此计数将被认为接近准确。在这个值之上，计数可能变得更加模糊。最大支持值为40000，高于此值的阈值与40000的阈值具有相同的效果。默认值是3000
```
POST /sales/_search?size=0
{
    "aggs" : {
        "type_count" : {
            "cardinality" : {
                "field" : "_doc",
                "precision_threshold": 100 
            }
        }
    }
}
```

> Counts are approximate重要的是近似的
