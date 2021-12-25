# Go-micro

## 一、为什么不继续使用 gRPC ?

> 1、管理麻烦

在客户端代码（consignment-cli/cli.go）中，我们手动指定了服务端的地址和端口，在本地修改不是很麻烦。但在生产环境中，各服务可能不在同一台主机上（分布式独立运行），其中任一服务重新部署后 IP 或运行的端口发生变化，其他服务将无法再调用它。如果你有很多个服务，彼此指定 IP 和端口来相互调用，那管理起来很麻烦

> 2、服务发现

为解决服务间的调用问题，服务发现（service discovery）出现了，它作为一个注册中心会记录每个微服务的 IP 和端口，各微服务上线时会在它那注册，下线时会注销，其他服务可通过名字或 ID 找到该服务类比门面模式。

为不重复造轮子，我们直接使用实现了服务注册的 go-micro 框架。

## 二、安装
```
go get github.com/micro/go-micro

go get github.com/micro/protoc-gen-micro


//go get -u github.com/micro/protobuf/proto
// go get -u github.com/micro/protobuf/protoc-gen-go
```

使用 go-micro 自己的编译器插件，在 Makefile 中修改 protoc 命令：
```
build:
	protoc --micro_out=$(GOPATH)/src/shippy/micro-service --go_out=$(GOPATH)/src/shippy/micro-service/proto/consignment proto/consignment/consignment.proto

//注意--micro_out的路径
```
执行make build之后发现目录proto/consignment下多了consignment.pb.go和consignment.pb.micro.go两个文件

## 三、服务端使用 go-micro

修改服务端代码 main.go 使用 go-micro
```

```