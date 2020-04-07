# ES聚合

## 一、single-value（单值聚合）
一个单值度量聚合，计算从聚合文档中提取的数值的平均值。这些值可以从文档中的特定数字字段提取，也可以由提供的脚本生成

> 从文档中的特定数字字段提取
```
GET company_es/_search
{
  "aggs": {
    "avg_capital_number": {//这个名字是自己随便取的
      "avg": {//聚合类型是avg（平均数）
        "field": "capitalNumber"//单值聚合
      }
    }
  }
}

------------------------------返回文档如下---------------------------------------
...
"aggregations" : {
    "avg_capital_number" : {//这个名字是搜索的时候定义的
      "value" : 454.9986790682733
    }
  }
```

> 基于脚本计算平均分数

```
GET company_es/_search
{
  "aggs": {
    "avg_capital_number": {
      "avg": {
        "script": {
          "source": "doc.capitalNumber.value"
        }
      }
    }
  }
}

------------------------------返回文档如下---------------------------------------
...
"aggregations" : {
    "avg_capital_number" : {
      "value" : 454.9986790682733
    }
  }


这将把脚本参数解释为内联脚本，使用简单的脚本语言，没有脚本参数。要使用存储的脚本，请使用以下语法

```