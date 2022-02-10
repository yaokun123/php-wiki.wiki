# es7.0新特性

## 一、Elasticsearch&Kibana 7.部署体验

> 1.1、Elasticsearch 7.0 默认自带 JDK
```
不用再为安装什么版本的 JDK和环境冲突而苦恼了，下载安装即可使用。 
对比可知，包大了200MB+，正是JDK的大小。
```

> 1.2、默认节点名称为主机名
```
不过仍然可以在elasticsearch.yml中显式配置。
实际业务场景中，以主机名区分不同节点比随机起名字更便于甄别，不易混淆。
```

> 1.3、默认主分片数改为1，不再是5。
```
"number_of_shards" :   5,    // 7.0之后改为1
"number_of_replicas" : 1
```

> 1.4、Elasticsearch 7.0 没有 Type 了，包括 API 层面的。
```
确切的说，正确的使用方法，使用默认的_doc作为type就可以了。
type会在8.X版本彻底移除
```

> 1.5、hits.total返回对象，而非仅结果值（注意：可能会影响到应用程序）
```
"hits":{
  "total":{
    "value":100,            // value表示匹配的匹配数
    "relation":"eq"         // relation表示值是准确的（eq）还是非准确的（gte）
  }
}
```

> 1.6、Kibana 支持全局开启“黑暗”模式

## 二、Elasticsearch7 革命性更新

> 2.1、查询相关性速度优化
```
Weak-AND算法在Term Query查询场景有3700%的性能提升。
如下所示，除了Term检索，Fuzzy，Phrase, Bool And .Bool OR都有大幅的性能提升！
```

![](https://ask.qcloudimg.com/http-save/yehe-1390885/wl0em4va34.jpeg?imageView2/2/w/1620)

啥是weak-and算法？核心原理：取TOP N结果集，估算命中记录数。
```
简单来说，一般我们在计算文本相关性的时候，会通过倒排索引的方式进行查询，
通过倒排索引已经要比全量遍历节约大量时间，但是有时候仍然很慢。
原因是很多时候我们其实只是想要top n个结果，一些结果明显较差的也进行了复杂的相关性计算，
而weak-and算法通过计算每个词的贡献上限来估计文档的相关性上限，从而建立一个阈值对倒排中的结果进行减枝，从而得到提速的效果。
```