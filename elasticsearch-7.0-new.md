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