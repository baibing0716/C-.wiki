# 一、getline函数详解
## 1.1 getline在不同文件中相同点、不同点
```
(1) #include <iostream> 头文件中

    作用：读入一行字符串，可以带空格等特殊字符串，遇到换行符终止，

          保存的str第二个参数类型是char* 类型

(2) #include <string> 头文件中

    作用：读入一行字符串，可以带空格等特殊字符串，遇到换行符终止;

          传入的第一个参数是stream，保存的str第二个参数类型是string类型
```
## 1.2 iostream头文件中的getline
```
重载形式如下：
（1）basic_istream& getline(char_type* str, std::streamsize cnt);                       # 等价于getline(s, n, '\n');   默认的分隔符'\n'

（2）basic_istream& getline(char_type* str, std::streamsize cnt, char_type delim);      # 只支持单个字符作为分隔符（只支持ASCII中一个字符作为分隔符）

参数解释：
str:  指向存储字符串的起始地址

cnt:  字符串的size

delim：分割符 【分隔符会被读取但不会被save】

函数解释：
cin.getline(str, 100, ',');               # 从标准输入中读取至多100个字符【100个字符包含结束符标记'\n'】,保存到str的字符数组中，
                                          # 在读取过程中若遇到(1)分隔符',' (2)终止符'\n' (3)读取字符长度达到设定的cnt  读取终止
                                          # 读取分割符会被读取，但不会被保存到str字符数组中

【示例】：
char s1[100], s2[100];
// 第一种方式的重载
cin.getline(s1, 100);
cout << s1 << endl;                       # 输出aa

// 第二种方式的重载
cin.getline(s2, 100, ',');             
cout << s2 << endl;                       # 输出aa
cin.getline(s2, 100, ',');          
cout << s2 << endl;                       # 输出bb
```
## 1.3 string头文件中的getline
```
重载形式如下：
istream& getline(istream& is, string& str, char delim);

istream& getline(istream&& is, string& str, char delim);

istream& getline(istream& is, string& str);                                # 同上类似istream& getline(istream& is, string& str, '\n'); 默认的分隔符为'\n'

istream& getline(istream&& is, string& str);                               # 同上类似istream& getline(istream&& is, string& str, '\n');

参数解释：
is:     数据来源的流

str：   保存数据的字符串

delim:  分隔符

函数解释：

与iostream中的getline不一致的地方是将输入流is作为第一个参数进行了传递

【示例】：
string str;
getline(cin, str);           # string中getline函数
cout << str << endl;         # 假定标准输入的字符串为 aa,bb,cc
getline(cin, str, ',');
cout << str << endl;         # 输出的结果为aa
```