# 使用PHPExcel导出的文件用最新版office无法打开

## 一、原因
>1.发送header()头之前，不知道又啥特殊字符输出（可能是BOM，也可能是其他），导致php报错！然后将报错内容输出到了Excel

>2.极大可能是：文件BOM头问题，生成的Excel文件头部添加了BOM头！

## 二、解决方案：
* 1、在输出Excel前，缓冲区中处理BOM头（可能是其他字符）
```
ob_end_clean();

ob_start();

在header()函数调用之前，清楚之前的错误输出！
```

* 2、有人第一步过后，问题未解决。通过ob_get_contents()查看导出内容，并未发现BOM头。
```
再就是应用了框架，返回的静态页输出成了excel文件。

试了以上方法后，还是没有问题，最后查看导出的文件内容，意识到是跳转到静态页导致的。

加上 exit($contents); 后问题解决。
```

来自：https://www.cnblogs.com/imustun/p/9156851.html