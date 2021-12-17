## 一、CMakeLists.txt文件的生成

> 1、编译并生成

可以参考：https://github.com/YuXiangZhao/nginx_cmake

编译并生成CMakeLists文件，但是在尝试中遇到perc.h file not found的问题

> 2、直接编辑CMakeLists文件

可以参考：https://stackoverflow.com/questions/26918459/using-local-makefile-for-clion-instead-of-cmake
```
# 亲测有效

cmake_minimum_required(VERSION 2.8.4)
project(mytest)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")

add_custom_target(mytest COMMAND make -C ${mytest_SOURCE_DIR}
                         CLION_EXE_DIR=${PROJECT_BINARY_DIR})

```

或

```
cmake_minimum_required(VERSION 3.3)
project(mytest)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")

add_custom_target(mytest ALL COMMAND mingw32-make WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
```