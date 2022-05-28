## 一、类和对象

### 1.1、类

1. c++中可以使用struct、class来定义一个类
```
struct和class的区别：
struct的默认权限是public
class的默认权限是private

// 类的定义
struct Person{
    // 成员变量
    int m_age;
    
    // 成员函数
    void run(){
        cout << m_age << " run() " << endl;
    }
};

// 类的定义
class Person{
public:
    // 成员变量
    int m_age;

    // 成员函数
    void run(){
        cout << m_age << " run() " << endl;
    }
};

Person person;
// 访问Person对象的成员变量
person.m_age = 10;

// 用Person对象调用成员函数
person.run();

// 通过指针间接访问person对象
Person *p = &person;
p->m_age = 30;
p->run();


// 变量名命名参考
全局变量：g_
成员变量：m_
静态变量：s_
常量：c_
``` 

