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
格式：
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
### 1.7 在程序中链接自定义静态库、系统静态库
```
不论是静态库还是动态库本质上是一堆cpp文件打包的二进制文件，对于使用者而言，不仅需要提供库名，也需要提供头文件（接口）;

链接库： 某个路径下源文件集合 + 静态库/ 动态库  打包生成一个 exe文件

CMAKE_MINIMUM_REQUIRED(VERSION 3.15)
PROJECT(test)

FILE(GLOB MAIN_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp)                 # 自己开发的源文件（.cpp中include了库提供的接口文件）
INCLUDE_DIRECTORIES(${CMAKE_CURRENT_SOURCE_DIR}/include)                  # 库的接口文件的路径

SET(LIBRARY_OUT_PATH /home/baibing/static/)
LINK_DIRECTORIES(${LIBRARY_OUT_PATH})                                     # 链接的静态库的路径 （可以指定多个路径）
LINK_LIBARAIES(calc)                                                      # 链接的静态库的库名 （可以指定多个库名）

ADD_EXECUTABLE(app ${MAIN_SRC})                                           # 编译自己的源文件 生成 可执行文件app

解释：
    如果链接的是系统提供的静态库文件               只需要指定链接的库名即可，不需要指定其路径

    自己开发的程序编译链接静态库文件生成可执行文件   可执行文件app本身已经包含了该库（如果是动态库则运行时加载，不会包含在app内）
```

### 1.8 在程序中链接动态库
#### 1.8.1 链接动态库的前言
```
格式：
     TARGET_LINK_LIBRARIES(
         <target>                                          
         <PRIVATE | PUBLIC | INTERFACE> 动态库名1
         <PRIVATE | PUBLIC | INTERFACE> 动态库名2
         ...
     )
解释：
     target指定要加载的动态库的名称
          1) 可能是一个源文件
          2) 可能是一个.so
          3) 可能是一个exe文件

     <PRIVATE | PUBLIC | INTERFACE> 动态库名1
          1) 前面的字段是动态库的权限 默认PUBLIC (提供符号表); 
          2) PRIVATE: 后面的库仅被link到target中，并且终结掉，target知道符号表中函数来自哪个库, 三方并不知道你调用了什么库;
          3) INTERFACE: 后面的库不会被link到target中，仅仅是提供符号表

重点：target若为.so 在link后面的若干个.so的时候，符号表具有传递性; 即 target链接动态库1、动态库2的时候，target可以调用动态库1、动态库2中的函数接口

TARGET_LINK_LIBRARIES(A B C)
TARGET_LINK_LIBRARIES(D A)                               # D 可以使用A、B、C中函数

TARGET_LINK_LIBRARIES(A PRIVATE B PRIVATE C)
TARGET_LINK_LIBRARIES(D A)                               # D 仅仅可以使用A中函数
```
#### 1.8.2 链接动态库实例
```
CMAKE_MINIMUM_REQUIRED(VERSION 3.15)
PROJECT(test)

FILE(GLOB MAIN_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp)                 # 自己开发的源文件（.cpp中include了库提供的接口文件）
INCLUDE_DIRECTORIES(${CMAKE_CURRENT_SOURCE_DIR}/include)                  # 库的接口文件的路径
LINK_DIRECTORIES(${CMAKE_CURRENT_SOURCE_DIR}/shared)                      # 要加载的自定义动态库的搜索路径

ADD_EXECUTABLE(app ${MAIN_SRC})

# exe文件执行要链接的动态库----放到最后一行
TARGET_LINK_LIBRARIES(app calc)                                           # app 要执行的应用程序 calc要链接的动态库名称
```