# 一、CMake之前准备
## 1.CMake外部构建的准备
### 1.1 隔离源码然后编译
```
外部构建的原因： cmake 会产生很多的临时文件，隔离源码和构建中间文件、构建结果
方式一：build的上一级目录即CMakeLists.txt和源码
（1）mkdir build

（2）cd build 

（3）cmake ..                                   // 表示CMakeLists在和build同级目录

    cmake .. -DCMAKE_CXX_STANDARD=11           // 编译的时候指定C++编译标准
```
### 1.2 简单CMakeLists.txt示例
```
CMAKE_MINIMUM_REQUIRED(VERSION 3.15)
PROJECT (HELLO)
SET(SRC_LIST main.c)
MESSAGE(STATUS "This is BINARY dir " ${HELLO_BINARY_DIR})
MESSAGE(STATUS "This is SOURCE dir "${HELLO_SOURCE_DIR})
ADD_EXECUTABLE(hello ${SRC_LIST})

改写：
CMAKE_MINIMUM_REQUIRED(VERSION 3.15)
PROJECT(HELLO)
ADD_EXECUTABLE(hello main.c)
```
### 1.3 自定义变量的设置、指定exe文件输出路径、指定编译C++标准
```
CMAKE_MINIMUM_REQUIRED(VERSION 3.15)
PROJECT(test)

SET(SRC_LIST add.cpp sub.cpp multi.cpp div.cpp main.cpp)              # 自定义变量
SET(EXECUTE_OUTPUT_PATH /home/baibing/aa/bb/cc)                       # CMAKE本身定义的宏变量--exe文件输出路径
SET(CMAKE_CXX_STANDARD 11)                                            # CMAKE本身定义的宏变量--C++的编译标准 

ADD_EXECUTABLE(hello ${SRC_LIST})
```

### 1.4 加载某一个目录下的所有源文件（以搜索的方式）
```
(1) AUX_SOURCE_DIRECTORY(被搜索路径 变量名)                              # 自动构建源文件列表=====将该目录下所有的源文件名 保存到变量当中

(2) FILE(GLOB/GLOB_RECURSIVE 变量名 搜索文件路径和文件类型)

示例1：
AUX_SOURCE_DIRECTORY(${CMAKE_CURRENT_SOURCE_DIR}/video/src, SRC_LIST_V)  # 指当前处理的 CMakeLists.txt 所在的路径下的/src目录下所有源文件保存到变量SRC_LIST
AUX_SOURCE_DIRECTORY(${CMAKE_CURRENT_SOURCE_DIR}/sound/src, SRC_LIST_S)
SET(SRC_LIST SRC_LIST_V SRC_LIST_S)                                      # 提取video/src/ 和 sound/src/源文件 保存到SRC_LIST变量中

示例2：
FILE(GLOB MAIN_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp)                # 必须指定路径及搜索文件类型

FILE(GLOB MAIN_HEAD ${CMAKE_CURRENT_SOURCE_DIR}/include/*.h)
```
### 1.5 编译源文件时指定其头文件搜索目录
```
FILE(GLOB MAIN_HEAD ${CMAKE_CURRENT_SOURCE_DIR}/include/*.h)

INCLUDE_DIRECTORIES(${MAIN_HEAD})                                        # 编译时指定头文件的路径

或INCLUDE_DIRECTORIES(绝对路径)
```

### 1.6 编译成库文件（动态库、静态库）
```
   ADD_LIBRARY(库名 STATIC/SHARED 源文件1 源文件2 ...) 

CMAKE_MINIMUM_REQUIRED(VERSION 3.15)
PROJECT(test)

FILE(GLOB MAIN_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp)             # 定义生成动态库的源文件
INCLUDE_DIRECTORIES(${CMAKE_CURRENT_SOURCE_DIR}/include)              # 编译动态库源文件的头文件搜索路径

SET(LIBRARY_OUT_PATH /home/baibing/shared/)                           # 指定动态库生成的路径
ADD_LIBRARY(calc SHARED ${MAIN_SRC})                                  # 最终生成的库名 libcalc.so

最后两个指令也可以改成如下：
SET(LIBRARY_OUT_PATH /home/baibing/static/)                           # 指定动态库生成的路径
ADD_LIBRARY(calc STATIC ${MAIN_SRC})                                  # 最终生成的库名 libcalc.a    

Linux格式生成库名：
     lib + 库名 + .so
     lib + 库名 + .a
Windows格式生成库名：
     lib + 库名 + .dll
     lib + 库名 + .lib
```