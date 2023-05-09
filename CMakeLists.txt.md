# 一、CMake之前准备
## 1.CMake外部构建的准备
### 1.1 隔离源码然后编译
```
外部构建的原因： cmake 会产生很多的临时文件，隔离源码和构建中间文件、构建结果
方式一：build的上一级目录即CMakeLists.txt和源码
（1）mkdir build

（2）cd build 

（3）cmake ..                                   // 表示CMakeLists在和build同级目录
```
### 1.2 简单CMakeLists.txt示例
```
PROJECT (HELLO)
SET(SRC_LIST main.c)
MESSAGE(STATUS "This is BINARY dir " ${HELLO_BINARY_DIR})
MESSAGE(STATUS "This is SOURCE dir "${HELLO_SOURCE_DIR})
ADD_EXECUTABLE(hello ${SRC_LIST})

改写：
PROJECT(HELLO)
ADD_EXECUTABLE(hello main.c)
```