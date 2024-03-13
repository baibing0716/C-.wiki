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

//输出结果得归一化---都按m的单位输出    语法：用户定义字面量（作用 定义string、number等类型的自定义字面量）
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
## 1.3 变量模板
```
变量模板： 模板化
```
# 二、字符串
## 2.1 C语言字符串
```
char* a = "Hello World";                           # a本身是一个指向char类型的指针    【a是一个指针变量，其值是可以改变的， 既能当右值，也能当左值】

char b[] = "Hello BJ";                             # b是一个字符数组                 【数组首元素地址是常量， 值不可变， 即只能当右值】 

区别：

a 是一个指针变量，a的值（指向）是可以改变的，但a只能指向（字符串）常量，指向的区域的内容不可改变；

b 是一个指针常量，b的值（指向）不能变；但b指向的目标（数组b在内存中的区域）的内容是可变的；

共同点：

作为函数的声明的参数的时候，char []是被当做char *来处理的！两种形参声明写法完全等效！

实例：

（1） 证明a、b可以作为左值、右值情况
a = b;   a = "str2";                //  两句话都OK

b = a;   b = "str3";                //  两句话都Error， b只能作为右值


（2） 证明a的内存区域只读、b的内存区域可写
gets(a);                            // 试图将读入的字符串保存到a执行的区域，运行崩溃;       a指向字符串常量，即指向的内存区域只读

gets(b);                            // OK                                               b执行它所代表的数组在内存中位置， 始终科协
```
## 2.2 C++字符串
```
string类 头文件 #include <string>

string转化为 char* char[]-------data()函数、c_str()函数

char* char[]转化为string-------直接赋值即可 
   
```
<hr/>

```
stringstream类 头文件 #include <sstream>
流的本质是一种对象， 流的好处统一了操作标准【流定义的类提供统一接口】；不需要直接操作数据只需要操作流即可。
流可以想象成一根管道，string、vector、map等是容器，数据可以从容器走向管道，管道也可以监视自身状态，但管道不存储数据，因此拷贝管道没有意义;
```
## 2.4 流的通用性质
```
1. 流的状态
strm::iostate        | strm流的iostate类静态成员，提供了表达式状态的完整功能

strm::badbit         | strm流的badbit类静态成员，指出流已经崩溃

strm::failbit        | strm流的failbit类静态成员，指出流操作失败了

strm::eofbit         | strm流的eofbit类静态成员，指出流达到了文件末尾

strm::goodbit        | strm流的goodbit类静态成员，指出流处于正常状态，未发生任何错误

2. 流的状态判断、get流状态、清除流状态、set流状态 函数
s.eof()              | 若流s的eofbit置位，则返回true    EOF end of file 当读入结尾时，不再读取； （1）Linux/MacOS/Windows Ctrl + Z表示结束

s.fail()             | 若流s的failbit或badbit置位，则返回true

s.bad()              | 若流s的badbit置位，则返回true

s.good()             | 若流s处于有效状态，则返回true

s.clear()            | 将流s中的所有条件状态位复位，将流的状态设置为有效。

s.clear(flags)       | 根据给定的flags标志位，将流s中对应的条件状态位复位。flags的类型是strm::flags

s.setstate(flags)    | 根据给定的flags标志位，将流s中的对应条件状态位置位。flags的类型是strm::flags

s.rdstate()          | 返回流s的当前条件状态，返回值类型为strm::iostate。

3. *****由于流对象不能够拷贝流状态*****，因此不能将流对象作为形参或返回值，通常情况下*****想要传递流必须以引用的方式*****进行传递和返回

fstream out1, out2;
out1 = out2;                //ERR 不能对流对象赋值
ofstream out3(ofstream);    //ERR 不能初始化ofstream参数
out2 = out3(out2);          //ERR 不能拷贝流对象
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
1010
bwx1150244@szvpafsw00003:~/workspace/private/leetcode$ vi toNBase.cpp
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

```
/*
解法一： 通用解法 长度不相等的字符串, 按照题意进行对齐-----补位

解法二: 双指针解法

字符串转化为数字的通用算法
int res = 0;
while(*str != '\0') {

    if (*str > '0' && *str < '9') {
        res = res * 10 + flag * (*str - '0');       // int flag是为-1 还是 1
        if (res < INT_MIN && res > INT_MAX) {       // 判断整数是否溢出
            res = 0;
            return res;
        }
        str++;
    }
}
*/
#include <string>
#include <sstream>
#include <iostream>
#include <algorithm>
#include <limits>
using std::string;
using namespace std;
int compareVersion_V1(string version1, string version2)
{
    int cnt1 = count(version1.begin(), version1.end(), '.');
    int cnt2 = count(version2.begin(), version2.end(), '.');
    cout << cnt1 << " " << cnt2 << endl;
    while (cnt1 < cnt2)
    {
        --cnt2;
        version1 += ".0";
    }
    while (cnt1 > cnt2)
    {
        --cnt1;
        version2 += ".0";
    }
    stringstream ss1(version1), ss2(version2);
    while (getline(ss1, version1, '.') && getline(ss2, version2, '.'))
    {
        cout << "ss1 = " << ss1.str() << ";  ss2 = " << ss2.str() << endl;
        if (stoi(version1) > stoi(version2)) return 1;
        else if(stoi(version1) < stoi(version2)) return -1;
    }
    return 0;


}


//双指针法
int compareVersion_V2(string version1, string version2)
{
    int i = 0, j = 0;
    int end = std::max(version1.size(), version2.size());
    while (i < end || j < end) {
        //将字符串v1 和 字符串v2 转化成整数进行比较
        int num1 = 0, num2 = 0;
        while (i < version1.size() && version1[i] != '.') {
            num1 = 10 * num1 + (version1[i++] - '0');
        }
        while (j < version2.size() && version2[j] != '.') {
            num2 = 10 * num2 + (version2[j++] - '0');
        }
        if (num1 > num2) return 1;
        if (num1 < num2) return -1;
        ++i;
        ++j;
    }
    return 0;
}

//解法三
int compareVersion_V3(string version1, string version2)
{
    stringstream ss1(version1), ss2(version2);
    int num1, num2;         //提取数字存放的res
    char c;                 //提取'.'
    while (ss1.good() || ss2.good())
    {
        ss1 >> num1;
        ss2 >> num2;
        cout << num1 << " " << num2 << endl;
        if (num1 > num2) return 1;
        else if (num1 < num2) {
            return -1;
        }
        num1 = 0, num2 = 0; //置0 为了不影响后续的比较
        ss1 >> c;           //跳过'.'
        ss2 >> c;
    }
    return 0;
}

int main()
{
    std::cout << "MAXINT = " << INT32_MAX << " MININT" << INT32_MIN << std::endl;
    string v1 = "1.0", v2 = "1.001";
    cout << "V1 res = " << compareVersion_V1(v1, v2) << endl;
    cout << "V2 res = " << compareVersion_V2(v1, v2) << endl;
}
```
# 四、C++的字符串和各种基础数据类型转换
```
基础数据类型转换为string，利用C++提供的to_string即可
#include <string>                             // to_string经过了重载

string to_string(int val)                                                int stoi(const string& str, size_t* idx = 0, int base = 10);
string to_string(float val)                                              float stof(const string& str, size_t* idx = 0);
string to_string(double val)                                             double stod(const string& str, size_t* idx = 0);
string to_string(long val)                                               long stol(const string& str, size_t* idx = 0, int base = 10);
string to_string(long double val)                                        long double stold(const string& str, size_t* idx = 0);
string to_string(long long val)                                          long long stoll(const string& str, size_t* idx = 0);
string to_string(unsigned val)                                
string to_string(unsigned long val)                                      unsigned long stoul(const string& str, size_t* idx = 0, int base = 10);
string to_string(unsigned long long val)                                 unsigned long long stoull(const string& str, size_t* idx = 0, int base = 10);

string转化为 char* char[]-------data()函数、c_str()函数

其它方式
    1）stringstream流的方式
    2）stoi()等函数族
    3）C语言系列的字符串转化为各种类型 
      (a) snprintf
      (b) atoi()等函数族
       double            atof(const char* str);
       int               atoi(const char* str);
       long int          atol(const char* str);
       double            strtod(const char* str, char** endptr);
       long int          strtol(const char* str, char** endptr, int base);
       unsigned long int strtoul(const char* str, char** endptr, int base);

char str1[] = "12345 This is test content";
char str2[] = "12ab";
char* res1 = NULL;                 // 未转化的部分
char* res2 = NULL;
long int num1 = strtol(str1, &res1, 10);
long int num2 = strtol(str2, &res2, 10);
printf("num1 = %ld, res1 = %s\n", num1, res1);
printf("num2 = %ld, res2 = %s\n", num2, res2);

输出结果：
num1 = 12345, res1 =  This is test content
num2 = 12, res2 = ab
```
<hr/>

```
char* char[]转化为string-------直接赋值即可 

（1）atoi()等函数族
（2）snprintf()格式化
（3）sstream流
```
# 五: 字符串的分割
```
(1) find + substr                              --- 常用
   size_t pos = -1, begin = -1, end = -1;
   string tmp;
   string str = "192.168.1.100";
   vector<string> res;
   do {
       pos = str.find('.', pos + 1);

       begin = end + 1;

       end = pos;

       tmp = str.substr(begin, end - begin);

       res.push_back(tmp);

   } while (pos != string::npos);

   for (int i = 0; i < res.size(); i++) {
       cout << res.at(i) << endl;
   }

(2) getline() + stringstream类                 --- 常用

    string src = "192.168.1.100";  // 分割的原串

    vector<string> vres;           // 存放分割后结果

    stringstream ss(src);

    while (getline(ss, src, '.')) {
        vres.push_back(src);              # 分割原串 不包含分隔符
    }
    for (int i = 0; i < vres.size(); i++) {
        cout << vres.at(i) << endl;       # 192 168 1 100
    }

(3) 单纯的getline一般分割的是cin字符串

string str;
vector <string> res;
while (getline(cin, str, '.'))
{
     res.push_back('.');
}

(4) stringstream 类只能以space键、tab键作为分割符分割
string str;
vector<string> vec;
stringstream ss;
getline(cin, str);
ss << str;
while (ss >> str)
{
    vec.push_back(str);
}
--------------------------------------------------------C语言的方式------------------------------
（5）strtok_r
char* strtok(char* str, const char* delim);

char* strtok_r(char* str, const char* delim, char** saveptr);      
// strtok_r是strtok的可重入版本（线程安全版本）;

实现原理：strtok函数中对于分割后剩余字符串存在一个静态变量中，多线程时会引起静态变量冲突，

而strtok_r则让用户传入的指针为每个用户的saveptr重新申请变量，保证了线程安全


char str[] = "now # is the time for all # good men to come to the # aid of their country";

char* delim = "#";                 // 第二个参数的类型char* 类型  

char* res = NULL;

char* saveptr = NULL;

res = strtok_r(str, delim, &saveptr);
while (res != NULL) {
    printf("res is \"%s\"\n", res);
    res = strtok_r(NULL, delim, &saveptr);
}
输出结果：
res is "now "
res is " is the time for all "
res is " good men to come to the "
res is " aid of their country"
（6）scanf默认是以WhiteSpace、Comma作为分隔符 【scanf是以键盘作为输入，sscanf是以字符串作为输入源】
int sscanf(const char* str, const char* format, ......);                           // 根据format的格式进行格式化数据 成功：返回转化后参数的个数 失败： -1

sscanf的几种妙用
（I） 分割字符串以特点格式
    char str[] = "now # is the time for all # good men to come to the # aid of their country";
    char s1[1024] = {};
    char s2[1024] = {};
    char s3[1024] = {};
    char s4[1024] = {};
    if (-1 != sscanf(str, "%[^#]#%[^#]#%[^#]#%s", s1, s2, s3, s4)) {       // format格式：%[^#] 匹配非#的任意字符，贪婪性
        printf("s1 = %s\n", s1);
        printf("s2 = %s\n", s2);
        printf("s3 = %s\n", s3);
        printf("s4 = %s\n", s4);
    }

匹配格式： 
 
 （A）%*s或%*d   跳过数据，%*2d选择跳过几个数字，不然%*d会跳过所有的数字 （跳过数字、跳过字符）

 （B）%[num]s    指定读取num数字所设置的宽度的数据（读几个数据）

  (C) %[a-z]     匹配a-z中任意字符（尽可能匹配）

  (D) %[abc]     匹配a、b、c中一个

  (E) %[^a]      匹配非a的任意字符

  (F) %[^a-z]    表示读取除a-z以外所有的字符

    char str1[100] = {};
    scanf("12345", "%s", str1);
    printf("str1 = %s\n", str1);                               // 输出结果：如果输入enter键结束 str1 = 【空】 如果输入Ctrl+D结束，输出结果 输入字符 =


    int year, month, day, hour, minute, second;
    sscanf("2023/08/14 09:26:53", "%d/%d/%d %d:%d:%d", &year, &month, &day, &hour, &minute, &second);
    printf("time = %d-%d-%d %d:%d:%d\n", year, month, day, hour, minute, second);       // 输出结果：time = 2023-8-14 9:26:53


    char str2[100] = {};
    sscanf("1234abcd", "%*d%s", str2);
    printf("str2 = %s\n", str2);                                // 输出结果：abcd  【跳过数字】


    char str3[100] = {};
    sscanf("1234+abc1234", "%[^]", str3);                       // 输出结果：str3 = 【结果为空】
    printf("str3 = %s\n", str3);


    char str4[100] = {};
    sscanf("1234+abc1234", "%[]", str4);                        // 输出结果：str4 = 【结果为空】
    printf("str4 = %s\n", str4);

    char str5[100] = {};
    sscanf("1234+abc1234", "%[^a-z]", str5);                    // 输出结果：str5 = 1234+【若遇到a-z则跳出匹配】
    printf("str5 = %s\n", str5);


    char str6[100] = {};
    sscanf("123456abcdefBFRGU7890", "%[1-9a-z]", str6);         // 输出结果：str6 = 123456abcdef【匹配1-9a-z】
    printf("str6 = %s\n", str6);


```
# 六、字符串查找
## 6.1 string头文件中的find系列函数
```
/*
    作用： 查找一个字符、字符串从pos开始
    
    参数： str 搜索的子串
           pos 搜索的起始位置【默认从0开始】
           
    返回值：
        成功：找到的子串的首字符位置
        失败：返回npos
*/
// (1) 第一类 查找区间[pos, npos]
----------------------------------------------------------------------------------------------------
size_type find( const basic_string& str, size_type pos = 0 ) const;
size_type find( CharT ch, size_type pos = 0 ) const noexcept;



// (2) 从左向右查找第一次出现的一个字符、字符串从pos开始; 

// 查找区间[pos, npos]， 模糊匹配
constexpr size_type find_first_of( const basic_string& str, size_type pos = 0 ) const noexcept;
size_type find_first_of( CharT ch, size_type pos = 0 ) const noexcept;


// (3) 从左向右查找最后一次出现的一个字符、字符串从[pos, npos]; 
constexpr size_type find_last_of( const basic_string& str, size_type pos = 0 ) const noexcept;
size_type find_last_of( CharT ch, size_type pos = 0 ) const noexcept;



// 以上函数的取反操作从右向左 查找区间[0, pos]; 因此pos = string::npos或pos = src.size() - 1;
size_type rfind( const basic_string& str, size_type pos = 0 ) const;
size_type rfind( CharT ch, size_type pos = 0 ) const noexcept;


constexpr size_type find_first_not_of( const basic_string& str, size_type pos = 0 ) const noexcept;
size_type find_first_not_of( CharT ch, size_type pos = 0 ) const noexcept;


constexpr size_type find_last_not_of( const basic_string& str, size_type pos = 0 ) const noexcept;
size_type find_last_not_of( CharT ch, size_type pos = 0 ) const noexcept;

##### 查找所有子串在主串中出现的位置
string str = "This is an example sentance.";
int i = 1;
int position = 0;
while ((position = str.find("e", position)) != string::npos) {
    cout << "pos" <<  "位置: " << position << endl;
    position++;
}
输出结果如下：
pos位置: 11
pos位置: 17
pos位置: 20
pos位置: 26
```
## 6.2 cstring头文件C字符串的查找
```
/*
    作用： 在源串str中查找单个字符ch匹配地址

    参数：
           str: 被检索的源串

           ch: 查找的特定子串
           
    返回值：

            成功：返回指向该字符串中第一次出现的字符的指针

            失败：返回NULL
*/
const char* strchr( const char* str, int ch );

      char* strchr(       char* str, int ch );


// 成功：在源串str中查找子串target首次匹配地址                     失败：NULL
const char* strstr(const char* str, const char* target );

char* strstr(  char* str, const char* target );


// 以上的镜像操作
const char* strrchr( const char* str, int ch );

      char* strrchr(       char* str, int ch );

      
const char* strrstr(const char* str, const char* target );

char* strrstr(  char* str, const char* target );
```
# 七、去除字符串前后的空格
```
---------------------------------------------erase--------------------------------
(1) iterator erase(iterator it)    删除指定位置（某个字符）

(2) iterator erase(iterator first, iterator last)   删除指定范围

(3) string& erase(size_t pos = 0, size_t len = npos) 删除指定长度

解释：（1）、（2）的返回值为迭代器string::iterator，（3）的返回值为string类型
string str = "This is an example sentance.";
（I）删除指定字符
string::iterator it = str.begin() + 9;
str.erase(it);
cout << str << endl;                                   // 输出结果: This is a example sentance.  如果直接：cout << str.erase(str.begin() + 9);报错

（II）删除指定范围
str.erase(str.begin() + 5, str.end() - 9);
cout << str << endl;                                   // 输出结果: This sentance. 如果直接 cout << str.erase(str.begin() + 5, str.end() - 9) << endl;

（III）删除指定长度
cout << str.erase(10, 8) << endl;                      // 输出结果：This is an sentance. 可以直接cout输出
---------------------------------------------erase--------------------------------

// 去除前空格
str.erase(0, str.find_first_not_of(" "));                                                       // 建议采用

str.erase(str.begin(), std::find_if(str.begin(), str.end(), std::not1(std::ptr_fun(::isspace))));


// 去除后空格
str.erase(str.find_last_not_of(" ") + 1);                                                      // 建议采用此种方式（可以去除任意想去掉的字符）

str.erase(std::find_if(str.rbegin(), str.rend(), std::not1(std::ptr_fun(::isspace))).base(), str.end());

// 去除前后空格
str.erase(remove_if(str.begin(), str.end(), [](char c){return c == ' ';}), str.end());        // 建议采用此种方式

std::string::iterator it = std::remove(str.begin(), str.end(), ' ');
str.erase(it, str.end());

########
boost库给出bind函数没有参数个数的限制
std::ptr_fun的作用：将函数转化为函数对象，原本的isspace只能当作一个函数指针，并不能作为参数进行传递 缺点：只能转化一元、二元的函数对象
std::not1的作用：构造一个与谓词结果相反的一元函数对象（原本函数参数有一个）
std::not2的作用：构造一个与谓词结果相同的二元函数对象（原本函数参数有两个）

#include <iostream>
#include <functional>      // std::not1
#include <algorithm>       // std::count_if
#include <vector>
using namespace std;
typedef struct IsOdd {
   bool operator() (const int& x)const {return x % 2 == 1;}
   typedef int argument_type;                                // argument_type是fuction<T>调用参数的类型
}IsOdd_t;

void test () {
   vector<int> v = {1, 2, 3, 4, 5};
   int cx = std::count_if(v.begin(), v.end(), std::not1(IsOdd()));  // calculate is not odd cnt
   std::cout << "num = " << cx << std::endl;
}

void test2() {
  int val[]  = {5, 3, 4, 9, 1, 7, 6, 2, 8};
  // 升序
  std::function<bool(int, int)> asc = [](int a, int b) {return a < b; }; // asc是函数对象 （升序操作）
  // 原本升序 实则是降序
  std::sort(val, val + 9, std::not2(asc));                               // asc是二元函数对象 取反（降序操作）
  for (auto& i : val) {
      std::cout << i << " ";
  }
  std::cout << endl;
}

int main()
{
   test();
   test2();
   return 0;
}
输出结果：
num = 2
9 8 7 6 5 4 3 2 1
```
## 八 字符串大小写转换
```
(1) algorithm的大小写转换

transform(str.begin(), str.end(), str.begin(), ::tolower);              # 字符串转换为小写 正确写法【::tolower】 ::表明该函数位于全局命名空间

transform(str.begin(), str.end(), str.begin(), ::toupper);

(2) C语言char []自定义实现大小写转换----本质就是如此
void myTolower(char* c)
{
    int len = strlen(c);
    for (int i = 0; i < len; i++) {
        if (c[i] >= 'A' && c[i] <= 'Z') {
            c[i] = c[i] + ('a' - 'A');             // c[i] += 32; 转化为小写
        }
    }
}
void myToUpper(char* c)
{
    int len = strlen(c);
    for (int i = 0; i < len; i++) {
        if (c[i] >= 'A' && c[i] <= 'Z') {
            c[i] = c[i] + ('A' - 'a');             // c[i] -= 32;  转化为大写
        }
    }
}
（3）对于单个字符转换
char ch = 'c';
toupper(ch);
tolower(ch);
```