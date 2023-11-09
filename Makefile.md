# 前言
```
1. 汇编阶段： 
  （1）由编译完成 【.s文件】 转化为 【.obj】文件； 【.obj】文件：可重定位的的二进制文件
  （2）生成各自的符号表，所有数据、指令都会生成符号
2. 链接阶段：
   (1) 合并所有的obj文件、合并符号表
   (2) 核心：符号的重定位【将符号所分配的虚拟地址 写回 之前未分配正确地址的地方】
3. 运行阶段：
   (1) 对进程运行的虚拟空间地址和实际物理地址进行映射，创建页目录和页表

   (2) 加载代码段和数据段

   (3) 把可执行文件的的入口地址写入到CPU和PC寄存器
```
![编译](https://img-blog.csdnimg.cn/8a7bec42e4154ba985819a19804dd864.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAcXFfMTQxMDg4ODU2Mw==,size_20,color_FFFFFF,t_70,g_se,x_16)
![](https://img-blog.csdnimg.cn/361324d4346449a88166f0217448dd95.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBAcXFfMTQxMDg4ODU2Mw==,size_20,color_FFFFFF,t_70,g_se,x_16)
# 一、Makefile文件的基本规则
```
目标 目标名称: 依赖1 依赖2 ......
    命令1
    命令2
    ......

解释：
   1）目标即要生成的文件。 目标文件的更新时间 晚于 依赖文件更新时间，说明依赖文件没有改动，不需要重新编译；否则需要重新编译并更新目标文件

   2）默认规则：第一个目标文件为终极目标

   3）依赖：目标文件由哪些文件生成

   4）命令：通过执行命令由依赖文件生成目标文件；默认每条命令前tab保持缩减

   5）all：makefile默认生成一个目标文件即算完成了编译，通过标签all可指定所需要生成的目标文件
```
# 二、变量
## 2.1 特殊变量
```
$^                    表示所有的依赖文件（常用）

$@                    表示生成的目标文件（常用）

$<                    代表第一个依赖文件（常用）

$*                    不包含扩展名的目标文件名称

$+                    所有的依赖文件,以空格分开,并以出现的先后为序,可能包含 重复的依赖文件

$?                    所有时间戳比目标文件晚的依赖文件,并以空格分开

$%                    如果目标是归档成员,则该变量表示目标的归档成员名称

示例：
SRC = $(wildcard *.c)
OBJ = $(patsubst %.c, %.o, $(SRC))
 
ALL: hello.out
 
hello.out: $(OBJ)
        gcc $< -o $@
 
$(OBJ): $(SRC)
        gcc -c $< -o $@
```
## 2.2 预定义变量
```
CURDIR

CC = gcc
CFLAGS =  -Wall -O -g

CXX = g++
CXXFLAGS = -Wall -O1 -g 

RM = rm -rf
```
## 2.3 变量的赋值
```
# 直接给变量赋值。                                   (赋值)
VAR = xxx                                            

# 是在该变量没有被赋值的情况下为其赋值。               (未被初始化?=)
VAR ?= xxx

# 将":="右边中包含的变量直接展开给左边的变量赋值。      (:= 右边展开)
VAR := xxx

# 追加赋值，可以往变量后面增加新的内容。               (append +=)
VAR += xxx
```
# 三. 指定头文件依赖、指定头文件路径、指定库文件路径、链接哪些库、
```
（1）指定头文件依赖
LVGL_DIR ?= ${shell pwd}

include $(LVGL_DIR)/lvgl/lvgl.mk
include $(LVGL_DIR)/lv_drivers/lv_drivers.mk
include $(LVGL_DIR)/lv_examples/lv_examples.mk


（2）指定头文件路径

-I /home/workspace/include                                 表示头文件的搜素路径为/home/workspace/include 

CFLAGS = -Wall -O -g -I /home/workspace/include            通常写法 

(3) 指定库文件路径

LDFLAGS = -L /usr/lib/ -L /path/to/myown/lib               通常写法 -L 个人自定义库路径

(4) 链接哪些库
LIBS = -lpthread -liconv                                   -l库名
```
# 四、Makefile函数
## 4.1 wildcard函数----获取文件列表，并用空格分开（最最常用）
```
Makefile函数的格式： $(函数名 参数)

$(wildcard 匹配规则)

SRC_FILES = $(wildcard src/*.c)                            # 获取src目录下所有的.c文件赋值给SRC_FILES变量
```
## 4.2 字符串处理函数
```
$(subst 源字符串, 目标字符串, 输入的字符串)                  # subst 字符串替换函数

$(patsubst 匹配规则, 替换规则, 输入的字符串)                 # patsubst 正则表达式字符串替换

-------------------------------------------------------------------------------------
INPUT_STR = hello world
OUTPUT_STR = $(subst hello, HELLO, $(INPUT_STR))

target1:
	@echo $(OUTPUT_STR)                               # 输出结果    HELLO world      
-------------------------------------------------------------------------------------
OBJ_FILES = $(patsubst %.c, %.o, hello.c)

target1:
	@echo $(OBJ_FILES)                                # 输出结果 hello.o  %是通配符，用于匹配任意多个字符串
-------------------------------------------------------------------------------------
```
## 4.3 去除文件路径中目录的部分
```
$(notdir 文件名)                                           # 通常结合wildcard函数一起使用，用wildcard取得带有文件的路径列表，再用notdir函数去掉前面路径

实例：
SRC = $(wildcard src/*.c)
SRC_FILES = $(notdir $(SRC))

target1:
	@echo $(SRC_FILES)
```
## 4.4 [Makefile内置函数查看](https://www.gnu.org/software/make/manual/html_node/Functions.html)

# 五.实例
```
# 默认架构
ARCH ?= x86

# 源文件目录
SRCS_DIR = src

# 头文件目录
INCS_DIR = inc

# 编译输出目录
BUILD_DIR = build

# 源文件
SRCS = $(wildcard $(SRCS_DIR)/*.c)

# 头文件
INCS = $(wildcard $(INCS_DIR)/*.h)

# 目标文件
OBJS = $(patsubst %.c, $(BUILD_DIR)/%.o, $(notdir $(SRCS)))

# C编译选项，显示警告
CFLAGS = -Wall

# 目标APP
TARGET_APP = hello_makefile

# 根据ARCH选择编译器
ifeq ($(ARCH), x86)
	CC = gcc
else
	CC = arm-linux-gnueabihf-gcc
endif

# 链接
$(BUILD_DIR)/$(TARGET_APP):$(OBJS) 
	$(CC) -o $@ $^ -I$(INCS_DIR) $(CFLAGS)

# 编译
$(BUILD_DIR)/%.o:$(SRCS_DIR)/%.c $(INCS)
	@mkdir -p $(BUILD_DIR)
	$(CC) -c -o $@ $< -I$(INCS_DIR) $(CFLAGS)

# 清除
clean:
	rm -rf $(BUILD_DIR)
.PHONY: clean ALL
```