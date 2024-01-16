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