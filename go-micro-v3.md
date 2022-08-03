# Go-micro V3使用注意事项

> 首先区分，Micro 3.0 和 go micro v3：

1. Micro 3.0 是开发go micro 架构的公司的一个云原生开发平台，付费，帮你维护微服务项目，只需要专注业务开发

2. go micro 是一个微服务架构

## 一、环境搭建
* 安装protobuf
* 安装依赖
* 安装micro工具

> 1.1、安装protobuf
linux

下载地址 [https://github.com/protocolbuffers/protobuf/releases](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fprotocolbuffers%2Fprotobuf%2Freleases)

新版本不需要执行autogen.sh脚本，直接./configure就行


```
tar zvxf protobuf-all-3.6.1.tar.gz
cd protobuf-3.6.1
 
./configure –prefix=/usr/local/
 
sudo make  #要编译很久一个小时，可以离开吃饭了
sudo make check
sudo make install

# 安装成功检查:
protoc -h
```

> 1.2、安装依赖

```
go get -u github.com/golang/protobuf/proto
go get -u github.com/golang/protobuf/protoc-gen-go

//注意 不要安装下面这个，下面是Micro3.0 云平台的安装工具
//go get github.com/micro/micro/v3/cmd/protoc-gen-micro

//安装asim/go-micro   这个是go micro 3.0 框架
go get github.com/asim/go-micro/cmd/protoc-gen-micro/v3
```


> 1.3、安装micro工具
```
//需要用到Micro 3.0 环境的micro 工具，可以快速构建项目，但是不使用这个库，用下面的
go get github.com/micro/micro/v3

// 下载go micro 3.0 库，下面库没有上面micro 工具
go get github.com/asim/go-micro/v3
```

asim/go-micro 比 micro/micro更加完整，多了很多我们开发所用的插件还有方法
例如 asim/go-micro 支持consul，而micro/micro 因为是个云平台，不需要你去考虑注册问题，所以没有

> 1.4、安装成功检查

检查GOPATH/bin 目录下是否有3个工具
micro protoc-gen-go protoc-gen-micro

## 二、创建服务

```
// 因为go get github.com/micro/micro/v3，所有可以执行micro命令
micro new helloworld

之后，按照提示执行命令即可
```

注意protoc 区别：

* 如果使用 go get github.com/micro/micro/v3/cmd/protoc-gen-micro

protoc 生成的 proto目录下， xx.pb.micro.go

```
import(
  context "context"
  api "github.com/micro/micro/v3/service/api"
  client "github.com/micro/micro/v3/service/client"
  server "github.com/micro/micro/v3/service/server"
)
```

* 使用go get github.com/asim/go-micro/cmd/protoc-gen-micro/v3

protoc 生成 xx.micro.go

```
import(
  context "context"
  api "github.com/asim/go-micro/v3/api"
  client "github.com/asim/go-micro/v3/client"
  server "github.com/asim/go-micro/v3/server"
)
```

我们选择asim包

## 三、修改为asim

> 3.1、修改main.go
```
import (
 "helloworld/handler"
 pb "helloworld/proto"

 //"github.com/micro/micro/v3/service"
 //"github.com/micro/micro/v3/service/logger"
 service "github.com/asim/go-micro/v3"
 "github.com/asim/go-micro/v3/logger"
)

func main() {
 // Create service
    // micro/micro 创建服务
 //srv := service.New(
 //  service.Name("helloworld"),
 //  service.Version("latest"),
 //)
    // asim/go-micro 创建服务
 srv := service.NewService(
         service.Name("helloworld"),
         service.Version("latest"),
     )
 // Register handler
 pb.RegisterHelloworldHandler(srv.Server(), new(handler.Helloworld))

 // Run service
 if err := srv.Run(); err != nil {
     logger.Fatal(err)
 }
}
```

> 3.2、修改go.mod
```
replace google.golang.org/grpc => google.golang.org/grpc v1.45.0
```

## 四、运行服务端
```
go run main.go
```

## 五、 测试服务
创建client/main.go

main.go，编写客户端
```
package main
import (
 "context"
 "fmt"
 "github.com/asim/go-micro/v3"
 helloworld "helloworld/proto"
)

func main() {
 // create a new service
 service := micro.NewService()

 // parse command line flags
 service.Init()

 // Use the generated client stub
 cl := helloworld.NewHelloworldService("helloworld", service.Client())

 // Make request
 rsp, err := cl.Call(context.Background(), &helloworld.Request{
     Name: "world",
 })
 if err != nil {
     fmt.Println(err)
     return
 }
 fmt.Println(rsp.Msg)
}
```