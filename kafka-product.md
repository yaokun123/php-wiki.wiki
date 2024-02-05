# Kafka生产者

## 一、必要的参数配置

> 1.1、bootstrap.server

该参数用来指定生产者客户端连接Kafka集群所需的broker地址清单，具体的内容格式为host1:port1,host2:port2,可以设置一个或多个地址，中间以逗号隔开，此参数的默认值为“”