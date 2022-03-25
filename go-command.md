# 一些不常见的Go命令参数详解

## 一、go build -x
-x会列出来go build调用到的所有命令。

如果你对Go的工具链好奇，或者使用了一个跨C编译器，并且想知道调用外部编译器用到的具体参数，或者怀疑链接器有bug；使用-x来查看所有调用。

## 二、go build -gcflags
这个参数将会传递给编译器。go tool compile -help列出来了所有我们可以传递给编译器的参数。

例如，禁用编译器优化和内联优化，你可以使用下面的参数：
```
go build -gcflags "-N -l"
```

## 三、go test -v
这个命令可以为测试提供完整的输出。它会打印测试名称、状态（成功或者失败）、测试所耗费的时间，还有测试的日志等等。

如果不使用-v参数来测试，输出很少很多，我经常使用-v参数来打开详细测试日志

## 四、go test -race
现在可以使用Go工具提供的-race参数进行竞争检测。它会检测并报告竞争。开发的过程中用这个命令来检测一下。
```
go test -race mypkg
go run -race mysrc.go
go build -race mycmd
```

## 五、go test -run
你可以在测试的时候通过-run参数来正则匹配过滤需要测试的代码。下面的命令只会运行test examples。
```
go test -run=Example
```

## 六、go test -coverprofile
当测试一个包的时候，可以输出一个测试覆盖率，然后使用命令go tool来在浏览器里面可视化。
```
go test -coverprofile=c.out && go tool cover -html=c.out
```

上面的命令将会创建一个测试覆盖率文件在浏览器打开结果。

```
测试fmt包
go test -coverprofile=c.out fmt
```

## 七、go test -exec
般很少有人知道Go的这个功能，你可以通过-exec插入另一个程序。这个参数允许通过Go工具完成一些外部工作。

一个常见的需求场景是你需要在一些宿主机上面执行一些测试。我们可以通过-exec命令调用adb命令来把二进制文件导入安卓设备并且可以收集到结果信息。

## 八、go get -u

如果你通过go get命令获取Go包，而这个包已经存在于本地的GOPATH，那么这个命令并不会帮你更新包。-u可以强制更新到最新版。

## 九、go get -d
如果你想clone一个代码仓库到GOPATH里面，跳过编译和安装环节，使用-d参数。这样它只会下载包并且在编译和安装之前停止。

## 十、go get -t
如果你的测试包的有附加的依赖包，-t可以一并下载测试包的依赖包。如果没有加这个参数，go get只会下载非测试包的依赖包。

## 十一、go list -f
这个命令可以列出来Go的所有包，并且可以指定格式。这个写脚本的时候很有用。






