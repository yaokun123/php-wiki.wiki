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

这两条命令会生成如下的两个文件：
xxx.pb.go
xxx_grpc.pb.go

在这两个文件中，包含了我们定义方法的go语言实现，也包含了我们定义的请求与相应的go语言实现。
简单来讲，就是protoc-gen-go已经把你定义的语言无关的message.proto转换为了go语言的代码，以便server和client直接使用。
```

## 三、服务端
我们在server目录下面创建一个server.go文件。
```
package main

import (
	"fmt"
	"golang.org/x/net/context"
	"google.golang.org/grpc"
	"google.golang.org/grpc/grpclog"
	"grpc-demo/hello"
	"net"
)

const Address = "127.0.0.1:50052"


// 定义helloService并实现约定的接口
type helloService struct{}

// HelloService Hello服务
var HelloService  = helloService{}

// SayHello 实现Hello服务接口
func (h helloService) SayHello(ctx context.Context, in *hello.HelloRequest) (*hello.HelloResponse, error) {
	resp := new(hello.HelloResponse)
	resp.Message = fmt.Sprintf("Hello %s.", in.Name)
	return resp, nil
}
func main() {
	listen, err := net.Listen("tcp", Address)
	if err != nil {
		grpclog.Fatalf("Failed to listen: %v", err)
	}
	// 实例化grpc Server
	s := grpc.NewServer()

	// 注册HelloService
	hello.RegisterHelloServer(s, HelloService)

	grpclog.Println("Listen on " + Address)

	s.Serve(listen)
}

//运行
go run main.go
```

## 四、客户端
我们在client目录下面创建一个main.go文件。
```
package main

import (
	"fmt"
	"golang.org/x/net/context"
	"google.golang.org/grpc"
	"google.golang.org/grpc/grpclog"
	"grpc-demo/hello"
)

const Address = "127.0.0.1:50052"
func main() {
	// 连接
	conn, err := grpc.Dial(Address, grpc.WithInsecure())
	if err != nil {
		grpclog.Fatalln(err)
	}
	defer conn.Close()

	// 初始化客户端
	c := hello.NewHelloClient(conn)

	// 调用方法
	req := &hello.HelloRequest{Name: "gRPC"}
	res, err := c.SayHello(context.Background(), req)

	if err != nil {
		grpclog.Fatalln(err)
	}

	grpclog.Infoln(res.Message)
	fmt.Println(res.Message)
}

//运行
go run main.go
```