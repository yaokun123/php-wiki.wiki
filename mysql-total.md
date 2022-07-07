## 一、redo_log
重做日志文件-非常重要 是用来保障数据不丢失的重要文件。重做日志 一般由这两个文件组成

* ib_logfile0

* ib_logfile1

```
innodb_log_file_size    4294967296
innodb_log_files_in_group   2
```