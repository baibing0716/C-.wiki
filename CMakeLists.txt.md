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
# 2. 字符串操作
```
LIST(APPEND 变量名 追加元素1 追加元素2 ......)

LIST(REMOVE_ITEM 变量名 要删除元素1 要删除元素2 ......)                     # 比如要制作一个库 但要过滤该文件夹目录下的若干个文件 则需要删除没有用的

LIST(LENGTH 变量名 新的变量名)                                             # 获取变量名的长度 保存到新的变量名中

LIST(GET 变量名 索引1 索引2 ... 新的变量名)                                 # 按照index获取变量名中的item index从0开始 -1表示最后一个，把item保存到新的变量名中

LIST(JOIN 变量名 连接符 新的变量名)                                         # 将原LIST的各个ele以新的连接符号连接起来 生成新的字符串变量 保存到新的变量名中

LIST(FIND 变量名 值 新的变量名)                                             # 在原LIST中查找值 若存在 新的变量名中存的是值在LIST中的index 不存在 返回-1

LIST(INSERT 变量名 指定索引 指定ele1 指定ele2......)                        # 在原LIST中指定位置 插入多个元素

LIST(PREPEND 变量名 指定ele1 指定ele2......)                               # 在原LIST中0号索引 插入多个元素

LIST(POP_BACK 变量名 [新的变量名])                                         # 在原LIST中删除最后一个元素 [保存到新的变量名中]

LIST(POP_FRONT 变量名 [新的变量名])                                        # 在原LIST中删除第一个元素 [保存到新的变量名中]

LIST(REMOVE_AT 变量名 索引1 索引3 ......)                                  # 删除指定索引的元素

LIST(REMOVE_DUPLICATES 变量名)                                            # 删除原LIST中重复的元素

LIST(REVERSE 变量名)                                                      # 反转原LIST中的各个元素

LIST(SORT 变量名 [COMPARE <compare>] [CASE <case>] [ORDER <order>])       # 对原LIST基于一定的规则排序

Compare可选:
    String        按照字母顺序排序
    FILE_BASENAME 按照basename对路径名进行排序
    NATURAL       按照自然数顺序进行排序

Case可选：  
    SENSITIVE     大小写敏感
    INSENSITIVE   大小写不敏感

Order可选：
    ASCENDING     升序
    DESCENDING    降序
示例：
SET(TEMP "tempStr")
FILE(GLOB MAIN_SRC1 ${CMAKE_CURRENT_SOURCE_DIR}/src1/*.cpp)
FILE(GLOB MAIN_SRC2 ${CMAKE_CURRENT_SOURCE_DIR}/src2/*.cpp)
LIST(APPEND MAIN_SRC1 ${MAIN_SRC1} ${MAIN_SRC2} ${TEMP})

FILE(GLOB MAIN_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp)
LIST(REMOVE_ITEM MAIN_SRC ${CMAKE_CURRENT_SOURCE_DIR}/src/test.cpp)      # 制作库的时候删除没用的test.cpp
```
# 3. 自定义宏的开关选项
```
#include <stdio.h>
#define NUMBER 3

int main()
{
   int a = 10;
#ifdef DEBUG
   printf("I am engineer, I can't climb!\n");
#endif
   for (int i = 0; i < NUMBER; ++i) {
       printf("hello cmake.\n");
   }
   return 0;
}

CMakeLists.txt中指定了

ADD_DEFINITIONS(-DDEBUG)                # -D宏名1 -D宏名2 ...... 指定编译时的多个宏名
```
# 4. CMakeLists.txt的嵌套
## 4.1 CMake的嵌套前言
```
1级节点
   2级节点（1）
       3级节点（a）

   2级节点（2）
       3级节点（b）

   2级节点（3）
       3级节点（c）
   ......

1级节点: 最顶层的节点也称根节点（除去root外其余全是子节点）

1级节点：CMakeLists.txt中的变量全局有效，所有的子节点都可以访问1级节点中定义的变量

父节点： 子节点可以使用父节点CMakeLists.txt中的变量

子节点： 子节点自己的变量只可以自己使用
```
## 4.2 CMake的嵌套命令
```
# 父节点编译的时候 编译子节点目录下的文件（指定父子关系）
ADD_SUBDIRECTORY(子节点的目录)                                 # 通常这样用 后面的2个可选参数一版都省略 
                                                              # binary_dir: 输出文件路径 EXCLUDE_FROM_ALL显示构建在子路径下的目标
|--CMakeLists.txt
|--calc
|   |--add.cpp
|   |--sub.cpp
|   |--mul.cpp
|   |--div.cpp
|   |--CMakeLists.txt
|
|--include
|   |--calc.h
|   |--sort.h
|
|--sort
|   |--insert.cpp
|   |--select.cpp
|   |--CMakeLists.txt
|
|--test1
|   |--calc.cpp
|   |--CMakeLists.txt
|
|--test2
|   |--sort.cpp
|   |--CMakeLists.txt

分析需求：
calc目录：   提供算法库
include目录：头文件定义(源文件引用该目录)
sort目录：   排序算法的实现
test1目录：  测试排序算法
test2目录：  测试算法库

算法库、排序算法可以制作成库; (生成静态库：库文件较少  生成动态库：库文件较多)
生成两个可执行文件 test1.exe test2.exe
```
## 4.3 写CMakeLists.txt
```
根节点的CMakeLists.txt
  cmake_minimum_required(VERSION 3.15)
  project(test)
  
  # 定义变量 --全局的提供给各个子节点
  # (1) 自定义生成静态库calc、sort的路径 路径若不存在则会自动创建
  set(LIBPATH ${PROJECT_SOURCE_DIR}/lib)

  # (2) 自定义生成最终exe文件的存放路径
  set(EXECPATH ${PROJECT_SOURCE_DIR}/bin)

  # (3) 自定义源文件包含头文件的路径（子节点若需要 需加载）
  set(HEADPATH ${PROJECT_SOURCE_DIR}/include)

  # (4) 自定义最终生成的库的名字
  set(CALCLIB calc)
  set(SORTLIB sort)
 
  # (5) 自定义最终生成的exe文件名字
  set(APPNAME1 app1)
  set(APPNAME2 app2)

  # (6) 当前节点添加子目录----目录名称必须保持一致
  add_subdirectory(calc) 
  add_subdirectory(sort)
  add_subdirectory(test1)
  add_subdirectory(test2)
```
<hr/>

```
calc目录下CMakeLists.txt

  cmake_minimum_required(VERSION 3.15)
  project(calc)
  
  # 搜索源文件
  aux_source_directory(./ SRC)
  # 源文件包含的头文件目录
  include_directories(${HEADPATH})                  # HEADPATH是父节点定义的
  # 指定当前库的输出路径
  set(LIBRARY_OUTPUT_PATH, ${LIBPATH})              # LIBPATH是父节点定义的 LIBRARY_OUTPUT_PATH是cmake本身的宏

  # 定义最终生成的库
  set(${CALCLIB} STATIC ${SRC})                     # CALCLIB也是父节点定义的
```
<hr/>

```
  sort目录下CMakeLists.txt

  cmake_minimum_required(VERSION 3.15)
  project(sort)
  
  # 搜索源文件
  aux_source_directory(./ SRC)
  # 源文件包含的头文件目录
  include_directories(${HEADPATH})                  # HEADPATH是父节点定义的
  # 指定当前库的输出路径
  set(LIBRARY_OUTPUT_PATH, ${LIBPATH})              # LIBPATH是父节点定义的 LIBRARY_OUTPUT_PATH是cmake本身的宏

  # 定义最终生成的库
  set(${SORTLIB} STATIC ${SRC})                     # CALCLIB也是父节点定义的
```
<hr/>

```
  test1目录下CMakeLists.txt

  cmake_minimum_required(VERSION 3.15)
  project(test1)
  
  # 搜索源文件
  aux_source_directory(./ SRC)
  # 源文件包含的头文件目录
  include_directories(${HEADPATH})                  # HEADPATH是父节点定义的
  # 链接静态态库的路径
  link_directories(${LIBPATH})
  # 要链接的静态库的名称
  link_libraries(${CALCLIB})
  # 设置exe文件的输出路径
  set(EXECUTABLE_OUTPUT_PATH ${EXECPATH})
  
  add_executable(${APPNAME1}, ${SRC})
```
<hr/>

```
  test2目录下CMakeLists.txt

  cmake_minimum_required(VERSION 3.15)
  project(test2)
  
  # 搜索源文件
  aux_source_directory(./ SRC)
  # 源文件包含的头文件目录
  include_directories(${HEADPATH})                  # HEADPATH是父节点定义的
  # 链接静态态库的路径
  link_directories(${LIBPATH})
  # 要链接的静态库的名称
  link_libraries(${SORTLIB})
  # 设置exe文件的输出路径
  set(EXECUTABLE_OUTPUT_PATH ${EXECPATH})
  
  add_executable(${APPNAME2}, ${SRC})
```
## 4.4 静态库生成的时候链接静态库、动态库
```
  sort目录下CMakeLists.txt

  cmake_minimum_required(VERSION 3.15)
  project(sort)
  
  # 搜索源文件
  aux_source_directory(./ SRC)
  # 源文件包含的头文件目录
  include_directories(${HEADPATH})                  # HEADPATH是父节点定义的
  # 指定当前库的输出路径
  set(LIBRARY_OUTPUT_PATH, ${LIBPATH})              # LIBPATH是父节点定义的 LIBRARY_OUTPUT_PATH是cmake本身的宏
  # 生成sort库的时候链接calc库
  link_directories(${LIBPATH})
  # 要链接的静态库名称
  link_libraries(${CALCLIB})

  # 定义最终生成的库
  add_library(${SORTLIB} STATIC ${SRC})                     # CALCLIB也是父节点定义的
  target_link_libraries(${SORTLIB} ${CALCLIB})              # 假设CALCLIB为.so 且得注释掉link_libraries(${CALCLIB})行
```