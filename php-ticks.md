# PHP ticks机制

PHP提供declare关键字和ticks关键字来声明ticks机制。

如：declare(ticks = N); 

这表示：在当前scope内，每执行N句internal statements（opcodes），就会中断当前的业务语句，去执行通过register_tick_function注册的函数（如果存在的话），然后再继续之前的代码。需要注意的是这里的N是指的PHP的一些OPCODE，而OPCODE与我们见到的PHP语句却不是一一对应的。


Zend引擎每执行1条低级语句就去执行一次 register_tick_function() 注册的函数。
可以粗略的理解为每执行一句php代码（例如:$num=1;）就去执行下已经注册的tick函数。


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