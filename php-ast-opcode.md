php使用的re2c在：Zend/zend_language_scanner.l

搜索re2c，查看设置的正则，发现每个关键字都返回一个token

token 在 Zend/zend_language_parser.c中定义

php使用的bison在：Zend/zend_language_parser.y

## 二、AST相关数据结构
```
_zend_ast

_zend_ast_list

_zend_ast_zval

_zend_ast_decl
```