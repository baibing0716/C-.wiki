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
