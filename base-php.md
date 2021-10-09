# 基础知识

为了更好的理解PHP7中zval的实现，我们先来了解下一些基本知识，包括数据类型，变量类型，与变量存储密切相关的堆栈等等基本知识

## 一、数据类型
在c语言中，基本的数据类型有int，double，long，char以及指针ptr。c语言中，数据类型在不同系统中长度不同。

```
#include<stdio.h>

int main(){
    printf("char sizeof = %d\n",sizeof(char));         //char sizeof = 1
    printf("int sizeof = %d\n",sizeof(int));           //int sizeof = 4
    printf("long sizeof = %d\n",sizeof(long));         //long sizeof = 8
    printf("char * sizeof = %d\n",sizeof(char *));     //char * sizeof = 8
    printf("void * sizeof = %d\n",sizeof(void *));     //void * sizeof = 8
    return 0;

```