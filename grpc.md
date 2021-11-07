## 一、环境配置

> 1.1、gRPC

```
go get google.golang.org/grpc
```

> 1.2、protocol buffers
```
brew info protobuf
```

> 1.3、protoc-gen-go
```
go install google.golang.org/protobuf/cmd/protoc-gen-go
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc

然后你看你的$GOPATH/bin路径，应该有标1和2的两个文件：
protoc-gen-go
protoc-gen-go-grpc
```

## 二、proto文件创建
```
syntax = "proto3"; // 指定proto版本
package hello; // 指定默认包名

option go_package = "hello";// 指定golang包名

// 定义Hello服务
service Hello {
  // 定义SayHello方法
  rpc SayHello(HelloRequest) returns (HelloResponse) {}
}

// HelloRequest 请求结构
message HelloRequest {
  string name = 1;
}


// HelloResponse 响应结构
message HelloResponse {
  string message = 1;
}
```

执行命令
```
protoc xxx.proto --go_out=. 
protoc xxx.proto --go-grpc_out=. 
```

## 三、