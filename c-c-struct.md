# 结构体

结构体是复合类型，把多个相同或不同类型的数据存放在一块连续的内存中

## 一、结构体定义和初始化
定义结构体时，它只是一个类型（模版），没有空间，不可以给结构体成员赋值
```
//关键字 struct 代表这是一个结构体类型
//stu是这个结构体的名字
//整个结构体的类型是struct stu
struct stu{
    int id;
    int age;
    char name[128];
};
```

定义结构体同时定义变量
```
struct stu{
    int id;
    int age;
    char name[128];
} a,b;//定义类型时，同时定义了两个结构体变量struct stu a,b;
```