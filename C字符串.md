# 一、字面量
## 1.1 原始字面量 
### 1.1.1 单引号和双引号的用法说起
```
ASCII码表 本身就指的是 键盘上的127个字符

单引号的作用是将引号内的字符变成整型值(该字符的ASCII值)《====》 单引号 引得是字符字面量

char c1 = 'A';      //表示的字符A

char c2 = 'A' + 1;  //表示的字符B

解析：

%c                  //A或B

%d                  //65或66

双引号的作用：引得是字符串 末尾会加'\0'《====》 也可以理解为常量字符串指针

1.1.2 原始字面量
#include <iostream>
#include <string>

using namespace std;

int main()
{
   string normal_str = "First str.\n Second str.\n Third str.\n";          //会识别转义字符
   string raw_str1   = R("First str.\n Second str.\n Third str.\n");       //不识别转义字符
   string raw_str2   = R"foo(First str.)foo";                              //输出First str. 前后的字符串必须保持一致
   string raw_str3   = R("First str.                                       
                          Second str.
                          Third str.");               
   return 0;
}
结论： string str = R"XXXX(字符串)XXXX"; 圆括号中是什么就是什么，格式内容都保留原封不动
```
## 1.2 自定义字面量
```
#include <iostream>
using namespace std;

//输出结果得归一化---都按m的单位输出
long double operator"" _mm(long double value){return value / 1000;}
long double operator"" _m(long double value){return value;}
long double operator"" _km(long double value){return value * 1000;}

int main()
{
    cout << "unit is mm " << 1.0_mm << endl;
    cout << "unit is m "  <<  1.0_m << endl;
    cout << "unit is km "  <<  1.0_km << endl;
}

输出结果：
0.001
1
1000
```
# 二、字符串
## 2.1 C语言字符串
## 2.2 C++字符串
```
string类 头文件 #include <string>

string转化为 char* char[]-------data()函数、c_str()函数

char* char[]转化为string-------直接赋值即可 
   
```
<hr/>
```
stringstream类 头文件 #include <sstream>
```