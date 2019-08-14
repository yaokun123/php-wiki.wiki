# Linux技巧

## 一、查看哪些文件中包含指定字符串
```
find . |xargs grep -n --color "宽"
```