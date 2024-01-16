## 一、磁盘篇

当客户端向 Elasticsearch 写入文档时候报错：cluster_block_exception [FORBIDDEN/12/index read-only / allow delete (api)];
在 elasticsearch 的日志文件中报错如下：flood stage disk watermark [95%] exceeded ... all indices on this node will marked read-only

出现如上问题多半是：磁盘使用量超过警戒水位线，索引存在 read-only-allow-delete 索引块数据。

报错表明数据节点的磁盘空间严重不足，并且已达到磁盘洪泛警戒水位线（磁盘使用率95%+，洪水泛滥的意思）。

为防止磁盘变满，当节点达到洪泛警戒水位线时，Elasticsearch 会阻止向该节点的任何索引分片写入数据，如果该数据块影响到相关的系统索引，可能会导致 Kibana 或者其他 Elastic Stack 功能不可用。

## 1.1、基础认知：磁盘三个警戒水位线

| 属性名        | 属性值    |  含义  |
| --------   | -----:   | :----: |
| cluster.routing.allocation.disk.watermark.low       | 85%      |   低警戒水位线    |
| cluster.routing.allocation.disk.watermark.high       | 90%      |   高警戒水位线    |
| cluster.routing.allocation.disk.watermark.flood_stage       | 95%      |   洪泛警戒水位线    |

## 1.2、修复指南

> 寻找到无法分配的索引分片
```
GET _cat/shards?v=true
GET /_cat/shards?v&s=state:asc
```

> 查询分片未分配的理由
```
GET _cluster/allocation/explain?pretty  // 这个命令只会展示出一条无法分配索引的分片的信息，包括无法分配的理由
GET _cluster/allocation/explain
{
    "index": "my-index",
    "shard": 0,
    "primary": false,
    "current_node": "my-node"
}
index:对应索引
shard:分片号
primary:是否主分片
current_node:节点名称
```

> 恢复写入，可以上调磁盘警戒水位线 
```
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.disk.watermark.low": "90%",
    "cluster.routing.allocation.disk.watermark.high": "95%",
    "cluster.routing.allocation.disk.watermark.flood_stage": "97%"
  }
}
```

> 恢复写入，应急使用(本质上是破除磁盘洪泛警戒水位线 95% 的 index.blocks.read_only_allow_delete 的限制，让索引继续可以写入数据)
```
PUT */_settings?expand_wildcards=all
{
  "index.blocks.read_only_allow_delete": null
}

PUT _all/_settings
{
  "index.blocks.read_only_allow_delete":null
}
```

> 重新分配(简单重试)
```
POST /_cluster/reroute?retry_failed=true
```

> 查询恢复情况
```
GET _cat/recovery/indexName?v
```

> 长期解决方案

作为长期解决方案，我们建议您将节点添加到受影响的数据层或升级现有节点实现节点磁盘扩容以增加磁盘空间。

要释放额外的磁盘空间，你可以使用删除索引 API 删除不需要的索引。DELETE my-index

> 重置磁盘警戒水位线操作

当长期解决方案到位时，可使用如下命令行重置磁盘警戒水位线。
```
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.disk.watermark.low": null,
    "cluster.routing.allocation.disk.watermark.high": null,
    "cluster.routing.allocation.disk.watermark.flood_stage": null
  }
}
```

## 二、CPU篇

![](https://github.com/yaokun123/images/blob/master/github/elasticsearch/es-cpu.png)

### 2.1、诊断 Elasticsearch 高 CPU 使用率

> 核查 CPU 使用率
```
GET _cat/nodes?v=true&s=cpu:desc
```

> 核查热点线程
```
GET _nodes/my-node,my-other-node/hot_threads
```

### 2.2、降低 CPU 使用率的实操方案
> 1、扩展集群

繁重的数据写入（indexing）和搜索负载会耗尽较小的线程池。为了更好地处理繁重的工作负载，向集群添加更多节点或升级（扩容）现有节点以增加容量。
> 2、分散批量请求

批量请求虽然比单个请求效率更高，但大型批量写入或多搜索请求需要大量 CPU 资源。

如果可能，提交较小的请求并在它们之间留出更多时间。

> 3、取消长时间运行的搜索

长时间运行的搜索会阻塞搜索线程池中的线程。
```
// 要检查这些搜索，请使用任务管理 API。
GET _tasks?actions=*search&detailed   // 其中：running_time_in_nanos 显示搜索运行了多长时间

// 可以使用 _cancel API 取消任务以释放资源：
POST _tasks/oTUltX4IQMOUUVeiohTt8A:464/_cancel
```

> 4、避免耗费资源的搜索
```
1、避免脚本 script 检索
2、少使用：fuzzy、regexp、prefix、wildcard检索
3、避免将 range 检索应用到 text 和 keyword 类型。
4、避免多表关联 Join 类型
5、使用 index.max_result_window 索引设置降低大小限制
6、使用 search.max_buckets 集群设置降低允许的聚合桶的最大数量
7、使用 search.allow_expensive_queries 集群设置禁用耗费资源的查询
```

## 三、断路器篇

### 3.1、啥是断路器

断路器（circuit breakers）都指定了它可以使用内存的限制。

Elasticsearch 包含多个断路器，用于防止操作导致内存溢出错误（OutOfMemoryError）。

此外，还有一个父级断路器（parent-level breaker），规定了所有断路器可以使用的内存总量。

如果Elasticsearch估计某项操作会导致内存使用率超过断路器设置的上限，它会停止操作并返回错误。

默认情况下，父级断路器在 JVM 内存使用率达到 95% 时触发。为了防止错误，官方建议在使用率持续超过 85% 的情况下，采取措施减少内存压力。

![](https://github.com/yaokun123/images/blob/master/github/elasticsearch/es-break.png)

