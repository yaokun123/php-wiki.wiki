# php内核分析-源码目录结构

## 一、目录概览

以php-7.0.12为例，看过源码的同学们应该发现源码目录多达十多个，下面是每个目录的说明。

|  目录  | 说明  |
|  ----  | ----  |
| TSRM  | 线程相关安全的实现 |
| Zend  | PHP解析器的核心实现 |
| build  | linux下编译相关的目录 |
| ext  | PHP的扩展 |
| main  | PHP的主要代码 |
| netware  | 网络目录，socket的定义与实现 |
| pear  | PHP扩展及应用的代码仓库 |
| sapi  | PHP的应用层接口 |
| scripts  | Linux下的脚本目录 |
| tests  | 测试脚本目录 |
| travis  | 用于构建，非PHP特有目录 |
| win32  | Windows下编译PHP的相关脚本 |