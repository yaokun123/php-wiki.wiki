# 编译和调试源代码

## 一、编译golang源代码

go的源代码是用go写的, 编译也需要一个可运行的go。首先我们从官网下载源代码和二进制文件

[go1.9.2.src.tar.gz](https://redirector.gvt1.com/edgedl/go/go1.9.2.src.tar.gz)

[go1.9.2.linux-amd64.tar.gz](https://redirector.gvt1.com/edgedl/go/go1.9.2.linux-amd64.tar.gz)

注意两个压缩包解压出来文件夹名称都是go, 我们解压到以下目录
```
源代码: ~/git_go/go_src
二进制: ~/git_go/go_bin
```

编译go之前需要设置环境变量
> GOROOT_BOOTSTRAP是go二进制文件夹的所在目录

> GO_GCFLAGS是编译go时使用的参数

```
export GOROOT_BOOTSTRAP=~/git_go/go_bin
export GO_GCFLAGS="-N -l"

// -N参数代表禁止优化
// -l参数代表禁止内联
// go在编译目标程序的时候会嵌入运行时(runtime)的二进制,禁止优化和内联可以让运行时(runtime)中的函数变得更容易调试
```



都准备好以后就可以进入go的源代码文件夹执行all.bash编译了