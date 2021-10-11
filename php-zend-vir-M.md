# Zend虚拟机

## 一、php代码的编译
PHP是解析型高级语言，事实上从Zend内核的角度来看PHP就是一个普通的C程序，它有main函数，我们写的PHP代码是这个程序的输入，然后经过内核的处理输出结果，内核将PHP代码"翻译"为C程序可识别的过程就是PHP的编译。

那么这个"翻译"过程具体都有哪些操作呢？

C程序在编译时将一行行代码编译为机器码，每一个操作都认为是一条机器指令，这些指令写入到编译后的二进制程序中，执行的时候将二进制程序load进相应的内存区域(常量区、数据区、代码区)、分配运行栈，然后从代码区起始位置开始执行，这是C程序编译、执行的简单过程。

同样，PHP的编译与普通的C程序类似，只是PHP代码没有编译成机器码，而是解析成了若干条opcode数组，每条opcode就是C里面普通的struct，含义对应C程序的机器指令，执行的过程就是引擎依次执行opcode，比如我们在PHP里定义一个变量:$a = 123;，最终到内核里执行就是malloc一块内存，然后把值写进去。

所以PHP的解析过程任务就是将PHP代码转化为opcode数组，代码里的所有信息都保存在opcode中，然后将opcode数组交给zend引擎执行，opcode就是内核具体执行的命令，比如赋值、加减操作、函数调用等，每一条opcode都对应一个处理handle，这些handler是提前定义好的C函数。

从PHP代码到opcode是怎么实现的？最容易想到的方式就是正则匹配，当然过程没有这么简单。PHP编译过程包括词法分析、语法分析，使用re2c、bison完成，旧的PHP版本直接生成了opcode，PHP7新增了抽象语法树（AST），在语法分析阶段生成AST，然后再生成opcode数组。

![](https://github.com/yaokun123/images/blob/master/github/php/php-zend-compile-opcode.png)

### 1.1、词法解析、语法解析

这一节我们分析下PHP的解析阶段，即 PHP代码->抽象语法树(AST) 的过程。

PHP使用re2c、bison完成这个阶段的工作:

* re2c: 词法分析器，将输入分割为一个个有意义的词块，称为token

* bison: 语法分析器，确定词法分析器分割出的token是如何彼此关联的

例如：
```
$a = 2 + 3;
```

词法分析器将上面的语句分解为这些token：$a、=、2、+、3，接着语法分析器确定了2+3是一个表达式，而这个表达式被赋值给了a，我们可以这样定义词法解析规则：
```
/*!re2c
    LABEL   [a-zA-Z_\x7f-\xff][a-zA-Z0-9_\x7f-\xff]*
    LNUM    [0-9]+

    //规则
    "$"{LABEL} {return T_VAR;}
    {LNUM} {return T_NUM;}
*/
```

然后定义语法解析规则：
```
//token定义
%token T_VAR
%token T_NUM

//语法规则
statement:
    T_VAR '=' T_NUM '+' T_NUM {ret = str2int($3) + str2int($5);printf("%d",ret);}
;
```

上面的语法规则只能识别两个数值相加，假如我们希望支持更复杂的运算，比如：
```
$a = 3 + 4 - 6;
```

则可以配置递归规则：
```
//语法规则
statement:
    T_VAR '=' expr {}
;
expr:
    T_NUM {...}
    |expr '?' T_NUM {}
;
```

这样将支持若干表达式，用语法分析树表示：

![](https://github.com/yaokun123/images/blob/master/github/php/php-zend-bison.png)

接下来我们看下PHP具体的解析过程，PHP编译阶段流程：

![](https://github.com/yaokun123/images/blob/master/github/php/php-zend-compile-opcode.png)

其中 zendparse() 就是词法、语法解析过程，这个函数实际就是bison中提供的语法解析函数 yyparse() ：
```
#define yyparse         zendparse
```

yyparse() 不断调用 yylex() 得到token，然后根据token匹配语法规则：

![](https://github.com/yaokun123/images/blob/master/github/php/php-zend-compile-opcode-2.png)

## 1.2、

## 二、函数实现

## 三、Zend引擎执行过程

## 四、面向对象实现

## 五、运行时缓存

## 六、Opcache