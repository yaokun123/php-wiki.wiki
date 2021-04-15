# PHP ticks机制

## 一、怎么定义ticks机制

PHP提供declare关键字和ticks关键字来声明ticks机制。如：declare(ticks = N); 

> tick是一个事件

> tick事件在每运行N条low-level statements就会放生一次，N由declare语句指定(Zend引擎每执行1条低级语句就去执行一次 register_tick_function() 注册的函数。)

> 能够用register_tick_function()来指定时间的handler，unregister_tick_function()与之相应

可以粗略的理解为每执行一句php代码（例如:$num=1;）就去执行下已经注册的tick函数。

## 二、low-level statements低级语句包含哪些？

> （1）简单语句：空语句（一个。号）。return, break, continue, throw, goto, global, static, unset, echo, 内置的HTML文本。分号结束的表达式等均算一个语句。

> （2）复合语句：完整的if、elseif, while, do...while, for, foreach, switch, try...catch等算一个语句

> （3）语句块：{}大括号算一个语句块

> （4）declare本身算一个复合语句


```
declare(ticks=1);
register_tick_function('test');

while (1){
    echo '基本语句1'.PHP_EOL;//执行之后，就去执行test
    echo '基本语句2'.PHP_EOL;//执行之后，就去执行test
    exit();
}

function test(){
    echo 'ticks语句1'.PHP_EOL;
    echo 'ticks语句2'.PHP_EOL;
}

输出：
ticks语句1
ticks语句2
基本语句1
ticks语句1
ticks语句2
基本语句2
ticks语句1
ticks语句2
```



```
register_tick_function('test');
declare(ticks=1){
    while (1){
        echo '基本语句1'.PHP_EOL;
        echo '基本语句2'.PHP_EOL;
        exit();
    }
}




function test(){
    echo 'ticks语句1'.PHP_EOL;
    echo 'ticks语句2'.PHP_EOL;
}

输出：
基本语句1
ticks语句1
ticks语句2
基本语句2
ticks语句1
ticks语句2
```