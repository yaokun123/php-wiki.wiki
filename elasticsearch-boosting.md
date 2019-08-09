# 使用相关性进行搜索

## 一、Elasticsearch的打分机制
确定文档和查询有多么相关的过程被称为打分（scoring）。尽管精确地理解Elasticsearch是如何计算文档得分这一点并不是必需的，但是对于如何使用Elasticsearch而言，它仍然是非常有帮助的。

### 1.1 文档打分是如何运作的
Lucene（以及其扩展Elasticsearch）的打分机制是一个公式，将考量的文档作为输入，使用不同的因素来确定该文档的得分。我们先讨论每个因素，然后通过这个公式将它们综合，来更好地解释整体的得分。正如之前所提，我们希望更为相关的文档被优先返回，在Lucene和Elasticsearch中这种相关性被称为得分。

在开始计算得分之时，Elasticsearch使用了被搜索词条的频率以及它有多常见来影响得分。一个简短的解释是，一个词条出现在某个文档中的次数越多，它就越相关。但是，如果该词条出现在不同的文档的次数越多，它就越不相关。这一点被称为TF-IDF（TF是词频，即term frequency），IDF是逆文档频率（inverse document frequency），现在我们将深入讨论每种类型的频率。

### 1.2 词频
考虑给一篇文档打分的首要方式，是查看一个词条在文本中出现的次数。举个例子，如果在用户的区域搜索关于Elasticsearch的get-together，用户希望频繁提及Elasticsearch的分组被优先展示出来。

![](https://github.com/yaokun123/images/blob/master/github/elasticsearch/elasticsearch-term-frequency.png)

图6-1　词频是一个词条在文档中的出现次数
第一个句子提到Elasticsearch一次，而第二个句子提到Elasticsearch两次，所以包含第二句话的文档应该比包含第一句话的文档拥有更高的得分。如果我们要按照数量来讨论，第一句话的词频（TF）是1，而第二句话的词频将是2。

### 1.3 逆文档频率
比文档词频稍微复杂一点的是逆文档频率（IDF）。这个听上去很酷炫的描述意味着，如果一个分词（通常是单词，但不一定是）在索引的不同文档中出现越多的次数，那么它就越不重要。使用几个例子更容易解释这一点。

![](https://github.com/yaokun123/images/blob/master/github/elasticsearch/elasticsearch-inverse-document-frequency.png)

词条“Elasticsearch”的文档频率是2（因为它出现在两篇文档中）。文档频率的逆源自得分乘以1/DF，这里DF是该词条的文档频率。这就意味着，由于词条拥有更高的文档频率，它的权重就会降低。

词条“the”的文档频率是3，因为它出现在所有的3篇文档中。请注意，尽管“the”在最后一篇文档中出现了两次，它的文档频率还是3。这是因为，逆文档频率只检查一个词条是否出现在某文档中，而不检查它出现多少次。那个应该是词频所关心的事情！

逆文档频率是一个重要的因素，用于平衡词条的词频。举个例子，考虑有一个用户搜索词条“the score”，单词the几乎出现在每个普通的英语文本中，如果它不被均衡一下，单词the的频率要完全淹没单词score的频率。逆文档频率IDF均衡了the这种常见词的相关性影响，所以实际的相关性得分将会对查询的词条有一个更准确的描述。

一旦词频TF和逆文档频率IDF计算完成，就可以使用TF-IDF公式来计算文档的得分。

### 1.4 Lucene评分公式

![](https://github.com/yaokun123/images/blob/master/github/elasticsearch/elasticsearch-score-mode.png)

## 二、boosting
boosting是一个可以用来修改文档的相关性的程序。boosting有两种类型。当索引或者查询文档的时候，可以提升一篇文档的得分。在索引期间修改的文档boosting是存储在索引中的，修改boosting值唯一的方法是重新索引这篇文档。鉴于此，我们当然建议用户使用查询期间的boosting，因为这样更为灵活，并允许用户改变主意，在不重新索引数据的前提下改变字段或者词条的重要性。

### 2.1 索引期间的boosting
当进行这种类型的boosting时，需要使用boost参数来设置字段的映射。例如，为了对group类型的name字段进行boost
```
localhost:9200/get-together
    "mappings":{
        "group":{
            "properties":{
                "name":{
                    "boost":2.0,//索引期间,boosting name字段的值
                    "type":"string"
                }
            }
        }
    }
```

在设置该索引的映射后，任何自动索引的文档就拥有一个boost值，运用于name字段的词条中（存储在Lucene索引的文章中）。再次强调一下，请记住这个boost的值是固定的（fixed），也就是说如果决定修改这个值，你必须重新索引文档。

不鼓励索引期间boosting的另一个原因是，boost的值是以低精度的数值存储在Lucene的内部索引结构中。只有一个字节用于存储浮点型数值，所以计算文档的最终得分时可能会丢失精度。

不鼓励索引期间boosting的最后一个原因是，boost是运用于一个词条的。因此，在被boost的字段中如果匹配上了多个词条，就意味着多次的boost，将会进一步增加字段的权重。

由于索引期间boosting的这些问题，最好是在进行查询的时候进行boost

### 2.2 查询期间的boosting
当进行搜索的时候，有几种方法进行boosting。如果使用基本的match、multi_match、simple_query_string或query_string查询，就可以基于每个词条或者每个字段来控制boost。几乎所有的Elasticsearch查询类型都支持boosting。如果这个还不够灵活，那么可以通过function_score查询，以更为精细的方式来控制boosting。

> 通过match查询，用户可以使用额外的boost参数来boost查询

```
"query":{
    "bool":{
        "should":[
            {
                "match":{
                    "description":{
                        "query":"elasticsearch big data",//查询期间，对这个match查询进行boosting
                        "boost":2.5
                    }
                }
            },
            {
                "match":{
                    "name":{
                        "query":"elasticsearch big data"//对于第二个match查询，不进行任何boosting
                    }
                }
            }
        ]
    }
}
```

### 2.3 跨越多个字段的查询
对于跨越多个字段的查询，如multi_match查询，也可以使用多个替换的语法。用户可以指定整个multi_match的boost，和刚刚看到的使用boost参数的match查询类似
```
　"query"：{
　　  "multi_match"：{
　　　    "query"："elasticsearch big data"，
　　　    "fields"：［"name"，"description"］，
　　　    "boost"：2.5
　　}
　} 
```

或者可以使用特殊的语法，只为特定的字段指定一个boost。通过在字段名称后面添加一个“^”符号和boost的值，用户可以告诉Elasticsearch只对那个字段进行boost。
```
　"query"：{
　　"multi_match"：{
　　　"query"："elasticsearch big data"，
　　　"fields"：［"name^3"，"description"］　←——使用^3 后缀，name 字段被boost 了3 倍
　　}
　}
```

在query_string查询中，可以使用特殊的语法来boost单个词条，在词条的后面添加^字符和boost的值。
```
　"query"：{
　　"query_string"：{
　　　"query"："elasticsearch^3 AND \"big data\""　←——使用^3 后缀，指定的词条被boost 了3 倍
　　}
　}
```

## 三、