## 一、磁盘篇

当客户端向 Elasticsearch 写入文档时候报错：cluster_block_exception [FORBIDDEN/12/index read-only / allow delete (api)];
在 elasticsearch 的日志文件中报错如下：flood stage disk watermark [95%] exceeded ... all indices on this node will marked read-only

出现如上问题多半是：磁盘使用量超过警戒水位线，索引存在 read-only-allow-delete 索引块数据。

## 1.1、基础认知：磁盘三个警戒水位线

| 属性名        | 属性值    |  含义  |
| --------   | -----:   | :----: |
| cluster.routing.allocation.disk.watermark.low       | 85%      |   低警戒水位线    |
| cluster.routing.allocation.disk.watermark.high       | 90%      |   高警戒水位线    |
| cluster.routing.allocation.disk.watermark.flood_stage       | 95%      |   洪泛警戒水位线    |