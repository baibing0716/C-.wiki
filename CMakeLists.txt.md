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
PROJECT(project name[CXX][C][Java])                                # 定义工程名称(工程名与生成的目标文件名称是没有任何关系的)

INCLUDE(file [OPTIONAL])                                           # 用来载入 CMakeLists.txt 文件

INCLUDE(module [OPTIONAL])                                         # 用来载入CMake模块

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

```
