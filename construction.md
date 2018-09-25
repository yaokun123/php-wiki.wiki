# 结构体

## 一、结构体声明
```
struct 结构体名称{
    结构体成员1；
    结构体成员2；
    结构体成员3；
 };
 
 eg:
 struct Book{
    char title[128];
    char author[40];
    float price;
    unsigned int date;
    char publisher[40];
 };
```

## 二、定义结构体类型变量
```
struct 结构体名称 结构体变量名

eg:struct Book book;
```

还可以在声明的时候直接定义
```
struct Book{
    char title[128];
    char author[40];
    float price;
    unsigned int date;
    char publisher[40];
} book;//注意这里有一个分号
```

## 三、访问结构体变量
要访问结构体成员，我们需要引入一个新的运算符号---点号(.)运算符。比如book.title就是引用book结构体的title成员，它是一个字符数组；而
book.price则是引用book结构体的price成员，它是一个浮点型的变量。

```
struct Book{
    char title[128];
    char author[40];
    float price;
    unsigned int date;
    char publisher[40];
} book;//注意这里有一个分号

int main(){
    //struct Book book;这里是定义结构体类型变量的另一种方式
    printf("请输入书名：");
    scanf("%s",book.title);
    printf("请输入作者：");
    scanf("%s",book.author);
    printf("请输入售价：");
    scanf("%f",&book.price);
    printf("请输入出版日期：");
    scanf("%d",&book.date);
    printf("请输入出版社：");
    scanf("%s",book.publisher);

    printf("数据录入完毕！\n");
    
    printf("书名：%s\n",book.title);
    printf("作者：%s\n",book.author);
    printf("售价：%.2f\n",book.price);
    printf("出版日期：%d\n",book.date);
    printf("出版社：%s\n",book.publisher);
    return 0;
}
```

## 四、