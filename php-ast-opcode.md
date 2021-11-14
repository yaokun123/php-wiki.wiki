php使用的re2c在：Zend/zend_language_scanner.l

搜索re2c，查看设置的正则，发现每个关键字都返回一个token

token 在 Zend/zend_language_parser.c中定义

php使用的bison在：Zend/zend_language_parser.y

## 二、AST相关数据结构
1、_zend_ast

2、_zend_ast_list

3、_zend_ast_zval

4、_zend_ast_decl

具体定义在Zend/zend_ast.h文件中

> _zend_ast
```
struct _zend_ast {
	zend_ast_kind kind; /* Type of the node (ZEND_AST_* enum constant) */
	zend_ast_attr attr; /* Additional attribute, use depending on node type */
	uint32_t lineno;    /* Line number */
	zend_ast *child[1]; /* Array of children (using struct hack) */
};
//child的个数由kind确定—_zend_ast_kind
//对于_zend_ast_kind中定义的list nodes需要强转为_zend_ast_list
```

> _zend_ast_list
```
typedef struct _zend_ast_list {
	zend_ast_kind kind;
	zend_ast_attr attr;
	uint32_t lineno;
	uint32_t children;//比_zend_ast多了个children，记录child的数量
	zend_ast *child[1];
} zend_ast_list;
```

> _zend_ast_zval
```
typedef struct _zend_ast_zval {
	zend_ast_kind kind;
	zend_ast_attr attr;
	zval val;//
} zend_ast_zval;
```

> _zend_ast_decl

```
//函数和类的定义
/* Separate structure for function and class declaration, as they need extra information. */
typedef struct _zend_ast_decl {
	zend_ast_kind kind;
	zend_ast_attr attr; /* Unused - for structure compatibility */
	uint32_t start_lineno;
	uint32_t end_lineno;
	uint32_t flags;
	unsigned char *lex_pos;
	zend_string *doc_comment;
	zend_string *name;
	zend_ast *child[4];
} zend_ast_decl;
```

## 三、调试

> 1、编辑源文件
```
vim index.php

<?php
$a = 1;
```

> 2、gdb调试(重点词法解析)
```
> gdb php

> b php_execute_script       //词法和语法分析发生在生命周期中的执行阶段

> b open_file_for_scanning   //第一步先要读取要解析的php文件

> b zendparse               //语法分析的入口

> b zendlex                 //词法分析的入口（语法分析时会调用词法分析）

> run index.php             //开始调试源文件

> bt                        //查看一下堆栈

> p *primary_file           //查看php_execute_script函数传入的文件指针

> c                         //进入下一个断点open_file_for_scanning

> bt                        //查看一下堆栈

> n                         //下一步

> p *file_handle            //打印文件

> c                         //进入下一个断点zendparse

> p language_scanner_globals//在open_file_for_scanning阶段会设置全局变量language_scanner_globals
                            //yy_cursor = 0x0000000100ef7000 "<?php\n$a = 1;\n"
                            //光标指向文件的头部，下面可以通过这个yy_cursor来查看解析过程
> c                         //进入下一个断点zendlex，进行词法分析

> n                         //下一步，ZVAL_UNDEF(&zv)，词法分析部分要先创建一个undefine zval
> n                         //下一步，retval = lex_scan(&zv);

> b lex_scan                //在词法分析的入口打个断点

> s                         //进入lex_scan函数

> p language_scanner_globals//全局变量language_scanner_globals

> n......                   //使用n可以查看词法解析过程，注意观察yy_cursor
                            //匹配顺序：< ? p h p \n
                            //RETURN_TOKEN(T_OPEN_TAG);返回一个tag的token

> p language_scanner_globals//yy_cursor = 0x0000000100ef7006 "$a = 1;\n"
                            //此时已经解析了<?php

> c                         //继续lex_scan函数

> n......                   //使用n可以查看词法解析过程，注意观察yy_cursor
                            //匹配顺序：$ a
                            //RETURN_TOKEN(T_VARIABLE);返回一个tag的token

> p language_scanner_globals//yy_cursor = 0x0000000100ef7008 " = 1;\n"
                            //此时已经解析了$a

> c                         //继续lex_scan函数

> n......                   //使用n可以查看词法解析过程，注意观察yy_cursor
                            //匹配顺序：' '
                            //RETURN_TOKEN(T_WHITESPACE);返回一个tag的token

> p language_scanner_globals//yy_cursor = 0x0000000100ef7009 "= 1;\n"
                            //此时已经解析了' '

> c                         //继续lex_scan函数

> n......                   //使用n可以查看词法解析过程，注意观察yy_cursor
                            //匹配顺序：=
                            //RETURN_TOKEN(yytext[0]);返回一个tag的token 

> p language_scanner_globals//yy_cursor = 0x0000000100ef700a " 1;\n"
                            //此时已经解析了=

...相同步骤再解析出' '(RETURN_TOKEN(T_WHITESPACE);)
...相同步骤再解析出1(RETURN_TOKEN(T_LNUMBER);)
...相同步骤再解析出;(RETURN_TOKEN(yytext[0]);)
...相同步骤再解析出\n(RETURN_TOKEN(T_WHITESPACE);)
```

> 3、调试语法解析（重点语法解析）
```
> gdb php

> b zendparse               //语法分析的入口

> b zendlex                 //词法分析的入口（语法分析时会调用词法分析）

> run index.php             //开始调试源文件

> p language_scanner_globals//yy_cursor = 0x0000000100ef4000 "<?php\n$a = 1;\n

//Zend/zend_language_parser.c     4749行创建ast的过程

> b 4749                    //如果不需要查看详细过程，只要ast结果，可以不要这个断点

> c                          //进入4749断点

> p yyn                      //(int) $1 = 80

> n

> c

> p language_scanner_globals//yy_cursor = 0x0000000100ef4000 "<?php\n$a = 1;\n"

> c

> p yyn                     //(int) $3 = 439
.........

//这个ast存在了CG(ast)下/compiler_globals
p compiler_globals.ast
```