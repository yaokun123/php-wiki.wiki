# gcc编译过程

## 一、分步编译

```
1、预处理：gcc -E hello.c -o hello.i
2、编译：gcc -S hello.i -o hello.s
3、汇编：gcc -c hello.s -o hello.o
4、链接：gcc hello.o -o hello
```

|  选项  | 含义 |
|  ----  | ----  |
| -E  | 只进行预处理 |
| -S  | 只进行预处理和编译 |
| -c  | 只进行预处理、编译和汇编 |
| -o  | 指定生成的文件名 |