# es的索引

在介绍索引之前，先介绍几个名词。理解他们将有助于你理解索引

## 一、名词介绍

### 索引
```
_index，文档存储的地方，类似于关系型数据中的数据库。

事实上，数据被存储和索引在分片中，索引仅仅是一个把一个或者多个分片分组在一起的逻辑空间。

索引名字必须是全部小写，不允许以下划线开头，不能包含逗号。
```

### 类型
```
_type，对应于关系型数据库中的表。（这个描述其实是不准确的，这里只是为了方便理解，具体区别请移步百度搜索）

每个类型type都有自己的映射或者结构定义，就像传统数据库表中的列一样。类型的映射会告诉ElasticSearch文档如何被索引。 

_type的名字可以是大写或者小写，不能包含下划线或者逗号。
```

### 映射
```
映射是指数据在每个字段中的解释说明。
映射机制用于进行字段类型确认，将每个字段匹配为一种确定的数据类型（string，number，boolean，date等）。 
_mapping参数指令用于参数某index下某type的映射情况。
不同类型的字段的索引方式是不同的，因此会导致查询结果不同。
ElasticSearch中的数据大致分为两类：确切值，全文文本。这也是ES区别于别的数据库的根本差异。
映射的重要参数:
type：即指定字段的类型；
index：控制字符串以何种方式被索引；analyzed表示全文文本形式，not_analyzed表示确切值形式 ，no表示不索引（即不能被搜索到）。string类型字段的默认值是analyzed。
analyzer：指定分析器（譬如whitespace，simple，english）。
```
[移步](http://git.yaokuntest.cn/root/first-project/wikis/mapping)

### 文档
```
档id是一个字符串，与_index和_type组合时，就可以在ElasticSearch中唯一标识一个文档。创建文档时，可以自定义_id，也可以让ES帮助自动生成。
```

## 二、索引管理
### 创建索引
```
PUT http://localhost:9200/shuidi/
{
  "settings": {
    "number_of_shards": 5,
    "number_of_replicas": 1
  },
  "mappings": {
    "company": {
      "properties": {
        "companyName": {
          "type": "text",
          "analyzer": "ik_max_word"
        },
        "companyNameStr": {
          "type": "keyword"
        },
        "companyNameDigest": {
          "type": "keyword"
        },
        "province": {
          "type": "keyword"
        },
        "establishDate": {
          "type": "keyword"
        },
        "companyType": {
          "type": "keyword"
        },
        "legalPerson": {
          "type": "keyword"
        },
        "capital": {
          "type": "keyword"
        },
        "companyCode": {
          "type": "keyword"
        },
        "creditNo": {
          "type": "keyword"
        },
        "authority": {
          "type": "keyword"
        },
        "companyStatus": {
          "type": "keyword"
        },
        "capitalNumber": {
          "type": "long"
        },
        "establishDuration": {
          "type": "integer"
        },
        "subdivideIndustry": {
          "type": "keyword"
        },
        "companyDesc": {
          "type": "text",
          "analyzer": "ik_max_word"
        },
        "queryTimes": {
          "type": "long"
        },
        "prefectureCity": {
          "type": "keyword"
        },
        "scoreSort": {
          "type": "long"
        },
        "isClaimed": {
          "type": "keyword"
        },
        "vipLevel": {
          "type": "integer"
        }
      }
    }
  }
}
```

## 三、数据相关操作
数据相关的操作有：
```
索引一个文档；PUT。
检索文档，检索文档的一部分；GET，以及_source参数。
检索文档是否存在；HEAD（返回200或者404）。
更新整个文档；PUT。
创建新的文档；POST（冲突时返回409）。
删除文档；DELETE（返回200或者404）。
文档局部更新；POST，以及_update参数。
检索多个文档；_mget参数指令，docs数组参数
批量更新；_bulk参数指令，可以包含create，index，update，delete动作。
```

## 四、分析
分析机制用于进行全文本的分词，以建立供搜索使用的反向索引。\
分析的过程如下：\
1.首先，标记化一个文本块为适用于倒排索引的单独的词term；\
2.然后，标准化这些词为标准形式，提供它们的可搜索性或者查全率。

### 字符过滤器
```
character filter：字符过滤器的工作是在标记化之前处理字符串，字符过滤器能够去除HTML标记，或者转换“&”为“and”等工作。
```

### 分词器
```
tokenizer：文档被标记化为独立的词，一个简单的分词器可以根据空格或者逗号将单词分开（这个在中文中不适用）。
```

### 标记过滤
```
token filter：分词后每个独立的词都通过标记过滤，标记过期能够修改词（譬如将大写转换为小写，将时态进行转换），去掉词（譬如去掉“a”， “and”， “the”等连词和冠词），或者增加词（譬如同义词）。
```

###ElasticSearch附带了一些预装的分析器，可以直接使用。

```
标准分析器:
这是ElasticSearch默认使用的分析器。对于文本分析，它对于任何语言都是最佳选择（如果没有特殊需求的话）。标准分析器根据Unicode Consortium定义的单词边界来切分文本，然后去掉大部分的标点符号，最后把所有词转换为小写。
简单分析器:
简单分析器将非单个字母的文本切分，然后把每个词转换为小写。
空格分析器:
空格分析器依据空格切分文本，不转换大小写。
语言分析器:
特定语言分析器适用于很多语言，能够考虑到特定语言的特性。 
例如，english分析器自带一套英语停用词库，这些词被移除之后，英语单词的主体含义依旧能被理解。
```

### 4.1 在索引创建时增加分析器
```
PUT http://localhost:9200/shuidi/
{
  "settings": {
    "number_of_shards": 5,
    "number_of_replicas": 1,
    "index":{//其他索引级别的设置
      "analysis":{//索引的分析设置
-----------------------------定制化分析器------------------------------------------
        "analyser":{//在分析器对象中设置定制分析器
          "myCustomAnalyzer":{//定制名为myCustomAnalyzer的分析器
            "type":"custom",//定制化类型
            "tokenizer":"myCustomTokenizer",//使用myCustomTokenizer对文本进行分词
            "filter":["myCustomFilter1","myCustomFilter2"],//指定文本需要经过两个过滤器
            "char_filter":["myCustomCharFilter"],//设置定制的字符串过滤器myCustomCharFilter，这会在其他分析步骤之前运行
          }
        },
-----------------------------分词器------------------------------------------
        "tokenizer":{
          "myCustomTokenizer":{//设置定制分词器的类型为letter
            "type":"letter"
          }
        },
-----------------------------定制过滤器------------------------------------------
        "filter":{
          "myCustomFilter1":{
            "type":"lowercase"
          },
          "myCustomFilter2":{
            "type":"kstem"
          }
        },
-----------------------------字符过滤器------------------------------------------
        "char_filter":{
          "myCustomCharFilter":{//定制的字符过滤器，将字符翻译为其他映射
            "type":"mapping",
            "mappings":["ph=>f","u=>you"]
          }
        }
      }
    },
    "mappings":{}
}
```

### 4.2在配置文件中添加分析器(elasticsearch.yml)
除了在索引创建时设置分析器，另一种设置定制分析器的方法是向Elasticsearch的配置文件中添加分析器。但是使用这种方法的时候需要折中考虑。如果在索引创建的时候设置分析器，那么无须重启Elasticsearch就能修改分析器。可是，如果在Elasticsearch的配置中指定分析器，那么需要重启Elasticsearch才能让分析器的修改生效。从另一方面来看，如果在配置中指定，创建索引时所需要发送的数据会更少。尽管在索引创建时进行设置，通常会获得更大的灵活性，但是如果你从未打算修改分析器，那么可以直接将它们放入配置文件中。
```
index:
    analysis:
        analyzer:
            myCustomAnalyzer:
                type:custom
                tokenizer:myCustomTokenizer
                filter:[myCustomFilter1,myCustomFilter2]
                char_filter:myCustomCharFilter
        tokenizer:
            myCustomTokenizer:
                type:letter
        filter:
            myCustomFilter1:
                type:lowercase
            myCustomFilter2:
                type:kstem
        char_filter:
            myCustomCharFilter:
                type:mapping
                mappings:["ph=>f","u=>you"]
```

### 4.3在映射中指定某个字段的分析器
```
"mappings": {
    "company": {
      "properties": {
        "companyName": {
          "type": "text",
          "analyzer": "ik_max_word"
        },
        "description":{
            "type":"string",
            "analyzer":"myCustomAnalyzer"//为description 字段指定myCustomAnalyzer 的分析器
        },
------------------------------------------------------------------
//如果想让某个字段完全不被分析处理，需要指定index字段为not_analyzed。
//这将使得文本作为单个分词来处理，不会受到任何修改（不会转为小写或者进行其他任何改变）。
        "name":{
            "type":"string",
            "index":"not_analyzed"//指定不要分析name字段
        }
```

### 4.4 使用API来分析文本
```
localhost:9200/_analyze?analyzer=standard
```

> NOTICE:详情可见分词章节

### 4.5 使用词条向量API来学习索引词条
当考虑合适的分析器时，前一节的_analyze端点是个很好的方法。但是对于特定文档中的词条，如果想学习更多内容，就存在一个比遍历所有单独字段更有效的方法。可以使用_termvector的端点来获取词条的更多信息。使用这个端点就可以了解词条，了解它们在文档中、索引中出现的频率，以及出现在文档中的位置。
```
localhost:9200:/get-together/group/1/_termvector?pretty=true
```

## 五、搜索
ElasticSearch不仅会存储文档，还会索引文档内容使之可以被搜索。 \
搜索使用_search指令。 \
返回内容包括hits，took，shards，timeout。 \
分页参数包括from以及size，要特别关注深度分页。\

## 六、查询
### 1.match_all：查询所有文档，是没有查询条件下的默认语句。

### 2.match：标准查询，不论需要全文本查询还是精确查询基本上都要用到它。

#### 如果使用match查询一个全文本字段，它会在真正查询之前用分析器先分析一下match的查询字符。(companyName为分词字段)
```
{
  "query": {
    "match": {
      "companyName": {
        "query": "上海凭安征信服务有限公司",
        "operator": "or"    #用来控制match查询匹配词条的逻辑条件，默认值是or，如果设置为and，表示查询满足所有条件；
        "minimum_should_match":"30%"    #当operator参数设置为or时，该参数用来控制应该匹配的分词的最少数量；
      }
    }
  }
}
注意：操作符可以改为and(改为and后每个分词后的词语都要匹配上才会有结果返回)
```
#### 如果使用match查询确切值（譬如数字、日期、布尔值、not_analyzed字符串），ES将会搜索给定值。(companyNameStr为未分词字段)
```
{
  "query": {
    "match": {
      "companyNameStr": "上海凭安征信服务有限公司"
    }
  }
}
```

### 3. match_phrase: 它匹配相对顺序一致的所有指定词语,但是并不是matchphrase可以直接对分词字段进行不分词检索
```
{
  "query": {
    "match_phrase": {
      "companyName": {
        "query": "上海凭安"
      }
    }
  }
}
只有分词后的短语按照文档分词顺序匹配上才返回文档

精确短语匹配也许太过于严格了，也许我们希望含有"quick brown fox"的文档也能够匹配"quick fox"查询，即使位置并不是完全相等的。
我们可以在短语匹配使用slop参数来引入一些灵活性：
{
    "query": {
        "match_phrase": {
            "title": {
                "query": "quick fox",
                "slop":  1
            }
        }
    }
}
slop参数告诉match_phrase查询词条能够相隔多远时仍然将文档视为匹配。相隔多远的意思是，你需要移动一个词条多少次来让查询和文档匹配？
```

### 4.match_phrase_prefix：短语匹配前缀,这种查询的行为与 match_phrase 查询一致，不同的是它将查询字符串的最后一个
词作为前缀使用
```
在之前的 前缀查询 中，我们警告过使用前缀的风险，即 prefix 查询存在严重的资源消耗问题，短语查询的这种方式也同样如此。前
缀 a 可能会匹配成千上万的词，这不仅会消耗很多系统资源，而且结果的用处也不大。
可以通过设置 max_expansions 参数来限制前缀扩展的影响，一个合理的值是可能是 50 ：

{
    "match_phrase_prefix" : {
        "brand" : {
            "query":          "johnnie walker bl",
            "max_expansions": 50
        }
    }
}
```

### 5.multi_match：多重匹配查询允许做match查询的基础上同时搜索多个字段。
```
{
  "query": {
    "multi_match": {
      "query": "上海凭安征信服务有限公司",    #查询字符串
      "fields": [                         #要查询的字段
        "companyName",
        "legalPerson",
        "*_name",                         #可以使用通配符指定字段
        "companyNameStr^3"                #使用插入符号（^）表示法可以提升单个字段
      ],
      "type":"best_fields"                #查询类型
      "minimum_should_match":"30%"
    }
  }
}
查询类型
1.best_fields：（默认）查找与任何字段匹配的文档，但使用 _score最佳字段。
2.most_fields：查找与任何字段匹配的文档，并组合_score每个字段。
3.cross_fields：对待字段与analyzer它们是一个大字段一样。在任何 字段中查找每个单词。
4.phrase：match_phrase对每个字段 运行查询并组合_score每个字段。
5.phrase_prefix/match_phrase_prefix：对每个字段 运行查询并组合_score每个字段。
```

### 6.bool：bool查询与bool过滤相似，用于合并多个查询子句。
```
不同之处在于：bool过滤可以直接给出是否匹配成功，而bool查询要计算每一个查询子句的_score。
* must：必须出现在匹配的文档中，并有助于得分。
* filter：必须出现在匹配的文档中。但是不同于 must查询的分数将被忽略。过滤器子句在过滤器上下文中执行，这意味着忽略评分并考虑使用子句进行高速缓存。
* must_not：不得出现在匹配的文档中
* should：应出现在匹配的文档中。
```

二次打分：https://www.cnblogs.com/pzblog/p/9088447.html
## 七、过滤
事实上有两种结构化语句：结构化查询，结构化过滤。二者非常相似，但是它们由于使用目的不同而差异。\
一条过滤语句会询问每个文档的字段值是否包含特定值；\
一条查询语句则询问每个文档的字段值与特定值得匹配程度如何；查询语句会计算每个文档与查询语句的相关性，给出一个相关性评分_score，并且按照相关性对匹配到的文档进行排序。
原则上来说，使用查询语句来做全文本搜索，或者需要进行相关性评分的时候；其他的情况下应该使用过滤语句。\

```
term：主要用于精确匹配哪些值，比如数字、日期、布尔值或者not_analyzed的字符串。

terms：terms和term有点类似，但是terms允许指定多个匹配条件。譬如某个字段指定了多个值，那么文档需要一起去做匹配。

range：过滤允许我们按照指定范围查找一批数据。操作符包含gt，gte，lt，lte。

exists&missing：exists和missing过滤用于查找文档中是否包含指定字段或者是否没有某个字段。

bool：bool过滤用来合并多个过滤条件的布尔逻辑。
包含如下操作符：
* must：多个查询条件完全匹配，相当于and；
* must_not：多个查询条件的相反匹配，相当于not；
* should：至少有一个查询条件匹配，相当于or；
```

## 八、查询与过滤条件合并
查询语句和过滤语句可以放在各自的上下文中。\
在ES API中可以看到许多带有query或者filter的语句，这些语句既可以包含单条query语句，也可以包含一条filter子句；也就是说，这些语句需要首先创建一个query或者filter的上下文关系。\
通常情况下，一条查询语句需要过滤语句的辅助，全文本搜索除外。\
search API中仅能包含query语句，所以需要用filtered来同时包含query和filter子句。\ 

带过滤的查询语句：
```
GET /_search
{
    "query": {
        "filtered": {
            "query": { "match": { "email": "business opportunity" }},
            "filter": { "term": { "folder": "inbox" }}
        }
    }
}
```

查询语句中的过滤：
```
GET /_search
{
    "query": {
        "filtered": {
            "filter": {
                "bool": {
                    "must": { "term": { "folder": "inbox" }},
                    "must_not": {
                        "query": {
                            "match": { "email": "urgent business proposal" }
                        }
                    }
                }
            }
        }
    }
}
```