# 单链表

## 一、单链表
```
int main(){
    struct Test{
        int x;
        int y;
        //struct Test test;//这样编译器会报错
        struct Test *test;
    };
    return 0;
}
```
![](https://github.com/yaokun123/images/blob/master/github/c/single-link-list.png)


## 二、单链表结构的申明
```
struct Book{
    char title[128];
    char author[40];
    struct Book *next;
};
```

## 三、在单链表中插入元素
![](https://github.com/yaokun123/images/blob/master/github/c/single-link-list-insert.png)
```

```