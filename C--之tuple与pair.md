# 一、pair定义了两个绑定数据类型结构
## 1 .pair实现
template <class T1, class T2> struct pair;                 //本质就是一个结构模板
## 2. pair属于tuple的一个特例
### 2.1 pair的构造
```
pari<T1 , T2> p1;                                         //创建一个空的pair对象，它的两个元素分别是T1 和T2类型，采用直初始化
pair<T1, T2> P1(V1 , V2);                                 //创建一个pair对象，它的两个元素分别是T1 和T2类型，其中first成员初始化为v1，而second 成员初始化为v2 
make_pair(v1 , v2);                                       //以v1和v2值创建一个新的pair对象，其元素类型分别是T1 和T2类型
```
### 2.2 获取pair结构中的值
```
p.first                                                  //返回p中名为first 的（公有）数据成员
p.second                                                 //返回p的名为second的（公有）数据成员
```
### 2.3 定义形同pair的结构
```
typedef pair<string, string> author;
author pro("May", "Lily");
author joye("James", "Joyce");
```
## 3. pair的使用
### 3.1 pair结构的构造
```
pair<int, int> p1;                                     //定义空的pair结构
pair<int, int> p2(3, 5);                               //用特定的值初始化pair结构
pair<int, int> p3(p2);                                 //用拷贝构造函数初始化pair结构
```
### 3.2 pair成员的访问及赋值
```
pair<string, string> p1("luffy", "Jinya");
cout << "p1.first = " << p1.first << endl;
cout << "p2.second = " << p2.second << endl;

string name = p1.sencond;                           //通过p1.second赋值给某字符串
cout << "name = " << name << endl;
```
### 3.3 make_pair构造新的pair类型对象
```
(1) make_pair的用法1
pair<int, string> p1;                              //原本的p1的类型为 int string
string name = "luffy";
int age = 20;
p1 = make_pair<name, age>;                         //现在的p1的类型为 string int
```
```
(2)利用make_pair对空的pair对象赋值
pair<int, string> p1;
p1 = make_pair<20, "luffy">;                       //利用make_pair来初始化p1
```
3.4 pair对象之间的赋值
pair<int, int> p1(6, 6);
pair<int, int> p2 = p1;                           //利用p1来对p2进行初始化赋值