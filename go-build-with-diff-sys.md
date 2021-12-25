# 交叉编译

Golang 支持在一个平台下生成另一个平台可执行程序的交叉编译功能。

## 一、Mac下编译Linux, Windows平台的64位可执行程序：
```
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build test.go
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build test.go
```

## 二、Linux下编译Mac, Windows平台的64位可执行程序：
```
CGO_ENABLED=0 GOOS=darwin GOARCH=amd64 go build test.go
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build test.go
```

## 三、Windows下编译Mac, Linux平台的64位可执行程序：
```
//mac
SET CGO_ENABLED=0
SET GOOS=darwin3
SET GOARCH=amd64
go build test.go

//linux
SET CGO_ENABLED=0
SET GOOS=linux
SET GOARCH=amd64
go build test.go
```