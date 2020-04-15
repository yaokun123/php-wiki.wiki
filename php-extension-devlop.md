# PHP扩展开发

## 一、为什么要开发PHP扩展
PHP有丰富的函数库，一般情况下已经足够我们使用。为什么还要开发PHP扩展呢？主要有以下几个原因：
> 如果应用是非常注重效率的，如复杂的图像算法，需要编写成PHP扩展。
> 有些系统调用不能用PHP直接访问，需要编写成扩展，例如使用Linux下的fork()函数创建一个进程。
> 如果想商业化一个应用，但是又不想暴露源代码，可以编写成扩展（当然还可以使用Zend公司的加密工具Zend Guard）

## 二、搭建PHP扩展框架

### 2.1、PHP源代码目录
目录 |描述 |   
-|-|-
ext | 这是存放动态和内建模块的目录，在这里可以找到所有PHP官方扩展，并且以后也会在这里编写扩展 | 
main | 包含PHP主要宏定义 | 
pear | 该目录就是“PHP扩展与应用库”目录，包含PEAR核心文件 |
sapi | 包含不同服务器抽象层的代码 | 
TSRM | Zend和PHP的“线程安全资源管理器”目录 |
Zend | 包含Zend引擎的所有文件。在这里你可以找到所有Zzend API定义个宏等 |

除了以上源码目录之外，还需要了解以下几个重要的头文件，因为在编写扩展的过程中，一般要把这些文件包含进来：

> main/php.h：位于main目录下。包含绝大部分PHP宏及PHP API定义
> Zend/zend.h：位于Zend目录下。包含绝大部分Zend宏及Zend API定义
> Zend/zend_API.h：位于Zend目录下。包含Zend API定义

### 2.2ext_skel工具
PHP内核开发人员为编写PHP扩展提供一个很好用的“自动构建系统”工具“ext_skel”。使用ext_skel可以很方便地搭建一个扩展框架。

ext_skel工具在PHP源码目录下的ext目录下。ext目录下有两个文件，ext_skel和ext_skel_win32.php，第一个在linux系统下使用，而ext_skel_win32.php则是在wiundows系统下使用的。