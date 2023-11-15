# 一、CMake前言
## 1.1 CMake的特点
```
  1. 在每个源码目录下都有一个 CMakeLists.txt.

  2. CMake 语句不区分大小写。一句一行，无行结束符号，注释用#

  3. CMake 实际也是一种编程语言。CMake 根据 CMakeLists.txt 自动生成 Makefile.

  4. CMake 比 Autotools 更简单明了
```
## 1.2 CMake CMakeLists.txt Make Makefile的关系
```
CMake: 是一个跨平台编译工具 解析的文件是CMakeLists.txt 通过CMakeLists.txt指定编译顺序、规则; 生成Makefile文件，然后再利用make工具，进行最后的编译生成可执行文件

make: 只针对Linux的编译工具 解析的文件是Makefile, 通过Makefile指定编译规则，生成可执行文件
```
# 二、CMake的语法规则
## 2.1 CMake的基本部分变量和指令规则
```
(1) 变量的值 = ${变量名};         --------- if语句中直接使用变量名

(2) 指令(参数1 参数2 ... 参数n)   ---------- 参数用空格 或 ";"进行分隔

(3) 内部构建：CMakeLists.txt所在的目录 与 源码的目录 在同一目录下

    外部构建: CMakeLists.txt所在的目录 与 源码的目录 不在同一目录下

(4) CMake的变量和指令
```
## 2.2 CMake的常用变量
```
(1) 工程路径有关的
PROJECT_BINARY_DIR、PROJECT_SOURCE_DIR                 # 工程目标文件目录

CMAKE_BINARY_DIR、CMAKE_SOURCE_DIR                     # 工程源文件目录

CMAKE_CURRENT_BINARY_DIR、CMAKE_CURRENT_SOURCE_DIR     # 指当前处理的 CMakeLists.txt 所在的路径

EXECUTABLE_OUTPUT_PATH                                 # 最终目标二进制文件存放目录

LIBRARY_OUT_PATH                                       # 最终目标库文件存放目录

CMAKE_INSTALL_PREFIX                                   # 目标文件安装目录，默认目录为/usr/local/bin

CMAKE_MODULE_PATH                                      # 定义自己的 CMake 模块所在路径

CMAKE_CURRENT_LIST_LINE                                # 用来输出CMakeLists.txt的路径

(2) 工程相关的
PROJECT_NAME                                           # 返回通过 PROJECT 指令定义的值

<project name>_BINARY_DIR                              # project name 工程目标文件

<project name>_SOURCE_DIR                              # project name 源文件

CMAKE_INCLUDE_CURRENT_DIR                              # 自动添加CMAKE_CURRENT_BINARY_DIR 和CMAKE_CURRENT_SOURCE_DIR 添加到当前 CMakeLists.txt 处理。

(3) 编译选项相关
CMAKE_C_FLAGS                                          # 设置C编译选项

CMAKE_CXX_FLAGS                                        # 设置C++编译选项

BUILD_SHARED_LIBS                                      # 默认设置静态库

CMAKE_ALLOW_LOOSE_LOOP_CONSTRUCTS                      # 开关选项，用来控制 if else 的书写方式

CMAKE_INCLUDE_DIRECTORIES_PROJECT_BEFORE               # 将工程提供的头文件目录始终至于系统头文件目录前面

(4) 系统相关、CMake版本相关的
CMAKE_MAJOR_VERSION、CMAKE_MINOR_VERSION、CMAKE_PATCH_VERSION      # 2.4.6 主版本 2 次版本 4 补丁版本 6

CMAKE_SYSTEM                                                       # 系统名称 如 Linux-2.6.26

CMAKE_SYSTEM_NAME                                                  # Linux

CMAKE_SYSTEM_VERSION                                               # 2.6.26

CMAKE_SYSTEM_PROCESSOR                                             # I386 处理器

UNIX                                                               # 类Unix平台（包括MacOs）

WIN32                                                              # 所有Windows平台
```
## 2.3 CMake指令 []表示可选参数
```
(1) 与工程相关的
CMAKE_MINIMUM_REQUIRED(VERSION version_num [FATAL_ERROR])          #检查 CMake 版本，若不满足，产生错误提示或退出

PROJECT(project name[CXX][C][Java])                                # 定义工程名称(工程名与生成的目标文件名称是没有任何关系的)

INCLUDE(file [OPTIONAL])                                           # 用来载入 CMakeLists.txt 文件

INCLUDE(module [OPTIONAL])                                         # 用来载入CMake模块

INCLUDE_DIRECTORIES(路径)                                          # 编译源文件时 指定头文件的搜索路径

ADD_EXECUTABLE(target source_file...)                              # 增加可执行目标文件，target 由 source_file 生成

ADD_SUBDIRECTORY(source_dir [binary_dir][EXCLUDE FROM ALL])        # 增加子目录

SUBDIRS(dir1 dir2 ...)                                             # 一次添加多个目录,即使外部编译，子目录体系仍然会被保存

ENABEL_TESTING                                                     # 不带任何参数，控制 Makefile 是否构建test目标，一般用在工程主CMakeList.txt 中

(2) 与变量相关的(自定义、环境变量、CMake定义的)
SET(var [value] [cache type docstring[force]])                     # 自定义变量指令如：SET(SRC_LIST main.cpp hello.cpp)

$ENV{NAME}                                                         # 调用系统环境变量

SET(ENV{变量名}值)                                                  # 设置环境变量值

(3) 与编译相关的
ADD_DEFINITIONS                                                    # 向编译器添加-D 定义

ADD_DEPENDENCIES(target_name 目标依赖项1 目标依赖项2)                # 定义 target 依赖的其他 target

ADD_LIBRARY(libname [SHARED|STATIC|MODULE] [EXCLUDE_FROM_ALL] source1 source2 … sourceN) # MODULE:在使用支持dydl动态库的系统有效,则默认为 SHARED

AUX_SOURCE_DIRECTORY(dir VARIABLE)                                 # 自动构建源文件列表

eg：AUX_SOURCE_DIRECTORY(. SRC_LIST)                               # 比较常用，将当前目录下所有的源文件名赋值给SRC_LIST变量

(4) 设置输出的信息
MASSEGE([SEND_ERROR|STATUS|FATAL_ERROR] “输出提示信息” …)

   (a) SEND_ERROR:产生错误，生成过程被跳过

   (b) STATUS:输出前缀为...的信息

   (c) FATAL_ERROR: 立即终止所有 CMake过程

(5) 获取目标属性
GET_TARGET_PROPERTIES(VAR target property)                                     # 获取目标属性

(6) 添加参数、获取命令的输入、输出返回值
EXEC_PROGRAM(program [ARGS args][OUTPUT_VARIABLE var][RETURN_VALUE value])
    
# ARGS 用于添加参数 OUTPUT_VARIABLE 用于获取命令输出 RETURN_VALUE 用于获取返回值
```
## 2.4 CMake的指令之INSTALL
### 2.4.1 install目标文件
```
格式：
INSTALL(TARGETS targets [
[ARCHIVE|LIBRARY|RUNTIME]                   # ARCHIVE 静态库文件 LIBRARY 动态库文件 RUNTIME 可执行文件
[DESTINATION <dir>]                         # DESTINATION 定义安装路径，如果是绝对路径则覆盖了CMAKE_INSTALL_PREFIX,否则是指相对 CMAKE_INSTALL_PREFIX 的相对路径
[PERMISSIONS permissions…]                  # 权限
[CONFIGGURATIONS [Debug|Release|…]]         # 配置 
[COMPONENT <component>]                     # 组件
[OPTIONAL]                                  # 选项
][…])
```
### 2.4.2 install普通文件
```
INSTALL(FILES files [                      # 安装普通文件可以指定权限，如果不指定，则默认是 644 权限
[DESTINATION <dir>]
[PERMISSIONS permissions…]
[CONFIGGURATIONS [Debug|Release|…]]
[COMPONENT <component>]
[OPTIONAL]
][…])
```
### 2.4.3 install目录
```
INSTALL(DIRECTORY dirs [                   # 安装目录可以指定权限，如果不指定，则默认是 644 权限
[DESTINATION <dir>]
[FILE_PERMISSIONS permissions…]
[DIRECTORY_PERMISSIONS permissions…]
[USE_SOURCE_PERMISSIONS permissions…]
[CONFIGGURATIONS [Debug|Release|…]]
[COMPONENT <component>]
[[PATTERN <pattern> | REGEX <regex>]
[EXCLUDE] [PERMISSIONS permissions…]]
[…])
```
## 2.5 FILE指令 读写文件、创建移除目录
### 2.5.1 读写文件
```
FILE(WRITE filename “message” …)                                           # 写文件

FILE(APPEND filename “message” …)                                          # 追加的方式写

FILE(READ filename variable)                                               # 读文件

FILE(GLOB variable [RELATIVE path] [globing expressions]…)                 # 全局变量

FILE(GLOB_RECURSE variable [RELATIVE path] [globing expressions]…)         # 递归全局变量

```
### 2.5.2 创建目录、移除目录
```
FILE(REMOVE [directory]…)                                                  # 移除目录

FILE(REMOVE_RECURSE [directory]…)                                          # 递归移除目录

FILE(MAKE_DIRECTORY [directory]…)                                          # 创建目录

FILE(RELATIVE_PATH variable directory file)

FILE(TO_CMAKE_PATH path result)

FILE(TO_NATIVE_PATH path result)
```
## 2.6 Find指令---查找变量、包
```
FIND_PATH(<VAR>name1 path1 path2 …)                            # 仅仅查找文件路径

FIND_FILE(<VAR>name1 path1 path2 …)                            # 查找文件全路径 包含文件名

FIND_LIBRARY(<VAR>name1 path1 path2 …)                         # 查找文件全路径 包含库名

FIND_PROGRAM(<VAR>name1 path1 path2 …)                         # 查找文件全路径 包含应用程序名

FIND_PACKAGE(<name> [major.minor]                              # 查找文件全路径 包含包名
[QUITE] 
[NO_MODULE] 
[[REQUIRED|COMPONENTS] [components…]])
```
# 三、CMake的逻辑控制语句
## 3.1 if语句
### 3.1.1 if的基本语法格式
```
格式：
if (表达式)
   cmd1(args...)
   cmd2(args...)
else if(表达式)
   cmd3(args...)
   cmd4(args...)
else (表达式)                        # SET(CMAKE_ALLOW_LOOSE_LOOP_CONSTRUCTS ON) 设置完此参数 else语句可以改写 else()即可
   cmd5(args...)
   cmd6(args...)
endif(表达式)



逻辑与、或、非：AND OR NOT

比较运算符： LESS GREATER  EQUAL

判断变量是否为空：IF(variable)                               # 空的定义：0 N NO OFF FALSE NOTFOUND

判断给定的指令是否是正确指令且能调用：IF (COMMAND 指令)

字符串比较大小：STRLESS STRGREATER STREQUAL

判断字符串是否匹配正则 IF(pattern MATCHES regex)

判断变量是否被定义: IF(DEFINED variable)                      # 如果变量被定义 则为真

判断文件、目录是否存在：IF(EXISTS dir) 或 IF(EXISTS file)

判断输入字符串是否为目录: IF(IS_DIRECTORY dirname)

判断两个文件file1、file2哪个更新 IF(file1 IS_NEWER_THAN file2) 
```
### 3.1.2 if语句实例
```
```
## 3.2 循环语句
### 3.2.1 WHILE 循环
```
WHILE (条件表达式)
   cmd1(args...)
   cmd2(args...)
ENDWHILE(条件表达式)
```
### 3.2.2 FOREACH循环
```
格式1（以列表的形式）：
    FOREACH(loopVar arg1 arg2 ...)
        cmd1(args...)
        cmd2(args...)
    ENDFOREACH(loopVar)

格式2 （在某个范围内循环）：
    FOREACH(loopVar RANGE total)
    ENDFOREACH(loopVar)

格式3 （在某个范围内以多少的步进进行循环）
    FOREACH(loopVar RANGE start end [step])
    ENDFOREACH(loopVar)
```
### 3.2.3 FOREACH循环实例
```
(1) AUX_SOURCE_DIRECTORY(. SRC_LIST)          # 每一个文件名
    FOREACH(F ${SRC_LIST})
        MESSAGE(${F})
    ENDFOREACH(F)

(2) FOREACH(loopVar RANGE 10)                 # 输出结果 0 1 2 3 4 5 6 7 8 9 10 
        MESSAGE(${loopVar})
    ENDFOREACH(loopVar)

(3) FOREACH(loopVar RANGE 5 15 3)             # 输出结果 5 8 11 14
        MESSAGE(${loopVar})
    ENDFOREACH(loopVar)
```
# 四、编译库的时候设置编译的属性
## 4.1 设置编译属性
```
- set_property()   

- target_include_directories(mylibrary PUBLIC {PROJECT_SOURCE_DIR}/include)          # 指定当前库的头文件的目录 （通常区别于include_directories写在较前）

- target_link_libraries(myapp mylibrary)                                             # 把mylibrary链接到myapp中

- target_link_options(INTERFACE)                                                     # 指定当前库的链接选项

- target_include_directions(INTERFACE)                                               # 头文件目录的重定向

- target_compile_options()                                                           # 当前库编译选项

- target_compile_definitions(INTERFACE)                                              # 当前库编译的宏定义

- target_sources(INTERFACE)                                                          # 当前库编译的源文件
```
## 4.2 public、private、interface解释
```
PUBLIC:       表示将指定的库或目标链接到目标，并将其作为链接接口的一部分;    这意味着当其他目标链接到当前目标时，也会自动链接这些PUBLIC作用域的依赖项

             【这样的依赖项将被传递给依赖于当前目标的其他目标】

PRIVATE:      PRIVATE表示将指定的库或目标链接到目标，但不将其作为链接接口的一部分; 这意味着这些PRIVATE作用域的依赖项只会影响当前目标

              【不会传递给依赖于当前目标的其他目标】

INTERFACE:    表示将指定的库链接到链接接口，而不进行实际的链接操作;          这意味着这些INTERFACE作用域的依赖项

              【不会对当前目标产生影响，但会被传递给依赖于当前目标的其他目标】
```