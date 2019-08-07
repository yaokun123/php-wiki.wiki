# 配置Elasticsearch

## 一、在elasticsearch.yml中指定集群的名称

可以在其config/目录中找到Elasticsearch的主要配置文件。

默认情况下，新的节点通过多播发现已有的集群——通过向所有主机发送ping请求，这些主机侦听某个特定的多播地址。如果发现新的集群而且有同样的集群名称，新的节点就会将加入他们。你需要定制化集群的名称，防止默认配置的实例加入到你的集群。为了修改集群名称，在elasticsearch.yml中解除cluster.name这一样的注释，并修改为：
```
cluster.name：elasticsearch-in-action
```

在更新文件之后，重启Elasticsearch。


## 二、通过logging.yml指定详细日志记录（新版为：log4j2.properties）
当发生一些错误的时候，应用日志是查找线索的首选。当你只是想看看发生了些什么的时候，日志同样很有用处。如果需要查看Elasticsearch的日志，默认的位置在解压zip或tar.gz包后的logs/目录。

Elasticsearch日志记录通过3类文件组织。
```
1、主要日志（cluster-name.log）——在这里将发现Elasticsearch运行时所发生一切的综合信息。
例如，某个查询失败或一个新的节点加入集群。

2、慢搜索日志（cluster-name_index_search_slowlog.log）——当某个查询运行得很慢时，Elasticsearch在这里进行记录。
默认情况下，如果一个查询花费的时间多于半秒，将在这里写入一条记录。

3、慢索引日志（cluster-name_index_indexing_slowlog.log）——这和慢搜索日志类似，
默认情况下，如果一个索引操作花费的时间多于半秒，将在这里写入一条记录。
```

为了修改日志选项，需要编辑logging.yml文件，它和elasticsearch.yml在同一个路径。Elasticsearch使用log4j，logging.yml中的配置选项是用于这个日志工具。

和其他设置一样，日志的默认选项是合理的。但是，假设需要详细的日志记录，最佳的第一步是修改rootLogger，它将影响所有的日志。现在我们还是使用默认值，但是如果想让Elasticsearch记录所有的事情，需要这样修改logging.yml的第一行：

```
rootLogger：TRACE，console，file
```

日志的级别默认是INFO，将会写入所有严重级别是INFO或更高的事件。

## 三、调整JVM设置(jvm.options)
作为Java的应用程序，Elasticsearch在一个JVM中运行。JVM和物理机器相似，拥有自己的内存。JVM有其自己的配置，而其最为重要的一点是有多少内存可以使用。选择正确的内存设置对于Elasticsearch的性能和稳定性而言非常重要。

Elasticsearch使用的大部分内存称为“堆”（heap）。默认的设置让Elasticsearch为堆分配了256 MB初始内存，然后最多扩展到1 GB。如果搜索和索引操作需要多于1 GB的内存，那些操作将会失败，而且在日志中会发现超出内存（out-of-memory）错误。反之，如果在只有256 MB内存的设备上运行Elasticsearch，默认的设置可能就分配了太多的内存。

个一劳永逸的方法来设置堆的大小，就是修改bin/elasticsearch.in.sh（Windows系统上是elasticsearch.bat）脚本。在文件的开始部分，在#！/bin/sh后面加入ES_HEAP_SIZE=500m。