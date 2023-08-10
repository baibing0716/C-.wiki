Welcome to the C- wiki!
链接时候报undefined reference to XXXXXX
1. 情况如下
   test.h      头文件中声明
   test.cpp    对应的实现文件
   main.cpp    中include "test.h"
在执行编译的时候g++ main.cpp时，会报test中函数undefined reference to XXXXXX，

原因是test.cpp是个孤立的文件，在执行编译命令，并没有将编译，所以在形成可执行文件时，无法进行链接；

解决方案： g++ main.cpp test.cpp -o test.exe（编译时将test.cpp得包含进去）

2. 头文件的包含形成了环状
    a.h 包含 b.h
    b.h 包含 c.h
    c.h 包含 a.h

在执行最终编译报错，会报a.h中的函数、变量undefined reference to XXXXXX

原因是： 头文件的包含关系形成了环状，编译器再次展开a.h无法识别

解决办法：理清头文件的包含关系，不能让头文件的包含关系形成环状

3. 头文件的宏名称"撞车"
#ifndef __TEST__
#define __TEST__
......
#endif // __TEST__

解释：__TEST__宏名有可能重复与别的文件，导致函数名、变量名出现undefined reference to XXXXXX

解决办法：宏名称尽量起的别致

4. 变量的名称出现undefined reference to XXXXXX

解释：文件内部的变量与别的文件中变量名称重复，编译器无法抉择到底使用哪个

解决办法：重定义文件名

leetcode的区间问题
https://mp.weixin.qq.com/s/ioUlNa4ZToCrun3qb4y4Ow