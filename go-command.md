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








