# Linux技巧

## 一、查看哪些文件中包含指定字符串
```
find . |xargs grep -n --color "宽"

-n:显示行号
--color:将指定字符串用特殊颜色标识
```