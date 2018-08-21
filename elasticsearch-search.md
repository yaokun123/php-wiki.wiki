# es的搜索

在[es的索引](https://github.com/yaokun123/php-wiki/wiki/elasticsearch-index)中，我们已经简略介绍了搜索，这一张单独提取出来讲一下搜索。

想要进阶，只知道如何使用 match 查询是不够的，我们需要理解数据以及如何能够搜索到它们。本章会解释如何索引和查询我们的数据让我们能利用词的相似度、部分匹配、模糊匹配以及语言感知这些优势。

理解每个查询如何贡献相关度评分 _score 有助于调试我们的查询：确保我们认为的最佳匹配文档出现在结果首页，以及削减结果中几乎不相关的 “长尾（long tail）”。

搜索不仅仅是全文搜索：我们很大一部分数据都是结构化的，如日期和数字。 我们会以说明结构化搜索与全文搜索最高效的结合方式开始本章的内容。

## 一、搜索API
用于搜索的REST API可以从_search端点访问
```
GET /索引名称/_search？q = *＆pretty

q=*参数表示匹配索引中的所有文档。
pretty参数返回漂亮的JSON结果。
```

回应数据说明
```
took：执行搜索的时间（以毫秒为单位）
timed_out：搜索是否超时
_shards：搜索了多少碎片，以及搜索碎片成功/失败的次数
hits：搜索结果
hits.total：符合我们搜索条件的文件总数
hits.hits：实际的搜索结果数组（默认为前10个文档）
hits.sort：对结果进行排序的键（按分数排序时丢失）
hits._score并且max_score：文档相关性打分
```

## 二、介绍查询语言

```
GET /索引名称/_search
{
  "query": { "match_all": {} },     #query部分告诉我们我们的查询定义是什么,match_all查询用来匹配所有文档的
  "from": 10,                       #分页
  "size": 10,                       #如果size未指定，则默认为10
  "sort": { "balance": { "order": "desc" } },        #排序
  "highlight": { "fields" : { "about" : {} } },      #高亮
  "_source": ["company_name", "company_name_digest"],#返回需要的几个字段
}
```

### query介绍

```

```


