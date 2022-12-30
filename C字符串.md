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

# 三、字符串转Int， Int转字符串的算法实现
```
ans = 7 num = 1 factor = 10
ans = 17 num = 0 factor = 100
23转换为16进制 = 17
ans = 1 num = 3 factor = 10
ans = 31 num = 0 factor = 100
49转换为16进制 = 31
ans = 0 num = 101 factor = 2
ans = 2 num = 10 factor = 4
ans = 2 num = 1 factor = 8
ans = 10 num = 0 factor = 16
1011转换为10进制 = 10

30
1010bwx1150244@szvpafsw00003:~/workspace/private/leetcode$ vi toNBase.cpp
int toNBase(int num, int base)
{
    int ans = 0, factor = 1;    // 转换后的结果 转换的因子
    while(num) {
        ans += factor * (num % base); // 转换后的结果base
        num /= base; // 转换后结果base
        factor *= 10;  // 10表示前base
        cout << "ans = " << ans << " num = " << num << " factor = " << factor << endl;
    }
    return ans;
}

// 将n进制下的数字转为10进制
int to10Base(int num, int base)
{
    int ans = 0, factor = 1;
    while(num) {
        ans += factor * (num %10);
        num /= 10;
        factor *= base;
        cout << "ans = " << ans << " num = " << num << " factor = " << factor << endl;
    }
    return ans;
}

// 将10进制转为n进制递归实现
vector<int> v;
void displayInBase(int num, int base)
{
    if (num == 0) {
        return ;
    }
    displayInBase(num/base, base);
    v.push_back(num % base);
}

// 用C语言的函数
void test()
{
    char buffer[20] = "1010";
    char* stop;

    // 将buffer的字符串转化为n进制的数字
    int num = strtol(buffer, &stop, 3); //转化了stop以3进制
    cout << endl << num << endl;

    //将10进制转化为n进制
    //itoa(num, buffer, 3);
    cout << buffer;
}
int main()
{
    cout << "23转换为16进制 = " << toNBase(23, 16) << endl;
    cout << "49转换为16进制 = " << toNBase(49, 16) << endl;
    cout << "1011转换为10进制 = " << to10Base(1010, 2) << endl;
    test();
    return 0;
}

```