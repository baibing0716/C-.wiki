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
### 3.4 pair对象之间的赋值
```
pair<int, int> p1(6, 6);
pair<int, int> p2 = p1;                           //利用p1来对p2进行初始化赋值
```
<hr/>

# 二、tuple是一个固定大小的不同类型值的集合，是泛化的std::pair。
```
pair<T1, T2> p1; 
tuple<T1, T2, ..., Tn> t1;                       //其中n是确定的
```
## 1. tuple的头文件
```
#include<tuple>
```
## 2. tuple的创建及初始化
```
tuple<T1, T2, T3, T4> t1;                                      //创建空的tuple对象
tuple<T1, T2, T3, T4> t2(1, "ID1001", "浦东", "166666666");    //创建tuple对象并初始化
tuple<T&> t3(ref&);                                           //tuple对象类型可以为引用且用引用对其初始化
make_tuple<T1, T2> t4(v1, v2);                                //make_pair创建tuple对象并初始化
```

## 3. tuple对象的类型为引用的特别说明
```
string name;
tuple<string&, int> t1(name, 20);                             //t1的第一个参数类型必须为引用类型才能对name进行赋值
//对tuple对象的第一个参数及string&进行赋值
get<0>.(t1) = "luffy";
cout << "name = " << name << endl;
```
输出结果：<br/>
name = luffy
## 4. tuple对象的操作说明
### 4.1 tuple对象的等价结构体
```
struct person
{
   string name;
   int age;
   char *addr;
};
等价tuple
tuple<string, int, char*> t1;
```
### 4.2 获取tuple集合中元素的个数、及集合元素的值
```
//获取元素的个数
tuple<int, char, double> t(10, 'A', 3.14);
cout << "tuple element's count = " << tuple_size<decltype(t)>::value << endl;
//获取tuple对象元素的值可以通过get<索引>(tuple对象名)方法进行获取；
cout << "tuple first element" << get<0>(t) << endl;
cout << "tuple second element" << get<1>(t) << endl;
cout << "tuple third element" << get<2>(t) << endl;
```
### 4.3 tuple不支持迭代，只能通过元素索引(或tie解包)进行获取元素的值。但是给定的索引必须是在编译器就已经给定，不能在运行期进行动态传递，否则将发生编译错误
```
for(int i = 0; i < 3; i++)
   cout << get<i>(t) << " ";
cout << endl;                                //编译失败
```
### 4.4 tuple元组获取其某个index的类型
```
tuple<string, int> tp("luffy", 20);
tuple_element<1, decltype(tp)>::type age;  //tuple_element第一个为元素的index 第二个通过decltype来推导类型
age = get<1>(tp);                          //将age 赋值为 元组tp的第一个index的值
cout << "age is "  << age << endl;    
```
### 4.5 利用tie进行对tuple和pair进行解元素的
```
tuple<int, string, int, string> t;
t = make_tuple(22, "luffy", 44, "Japan");
string name, addr;
int age, areaCode;
tie(age, name, areaCode, addr) = t;
cout << "age = " << age << endl;
cout << "name = " << name << endl;
cout << "areaCode = " << areaCode << endl;
cout << "addr = " << addr << endl;
```
### 4.6 有时候tuple包含的多个元素时只需要其中的一个或两个元素，如此可以通过std::ignore进行变量占位，这样将会忽略提取对应的元素。
```
tuple<int, string, int, string> t;
t = make_tuple(22, "luffy", 44, "Japan");
string name, addr;
int age, areaCode;
tie(age, name, std::ignore, std::ignore) = t;
cout << "age = " << age << endl;
cout << "name = " << name << endl;
cout << "areaCode = " << areaCode << endl;
cout << "addr = " << addr << endl;

以上这不会打印areaCode的值 及 addr的值
age = 22
name = luffy
areaCode =
addr = 
```
### 4.7 tuple元素对引用的使用
```
    tuple<string, int, float> t1("luffy", 88, 92.5);
    string name;
    int height;
    float weight;
    auto t2 = make_tuple(std::ref(name), std::ref(height), std::ref(weight)) = t1;

    cout << "Before change:" << endl;
    cout << name << "--" << height << "--" << weight << ";" << endl;

    //修改引用的值
    name = "beijing";
    height = 200;
    weight = 107.4;
    cout << "After Change:" << endl;
    cout << "name = " << get<0>(t2) << ", ";
    cout << "height = " << get<1>(t2) << ", ";
    cout << "weight = " << get<2>(t2) << endl;


    cout << "name = " << get<0>(t1) << ", ";
    cout << "height = " << get<1>(t1) << ", ";
    cout << "weight = " << get<2>(t1) << endl;
```

输出结果：<br/>
Before change:<br/>
luffy--88--92.5;<br/>
After Change:<br/>
name = beijing, height = 200, weight = 107.4<br/>
name = luffy, height = 88, weight = 92.5<br/>
<hr/>

# 三、类内静态成员函数、静态成员变量
## 3.1 静态成员变量

类内的非静态成员变量： 每个类对象都有自己的拷贝<br/>

类内的静态成员变量  ： 不管有多少个对象，静态数据成员在程序中也只有一份拷贝, 由该类型的所有对象共享访问。<br/>

## 3.2 静态成员变量带来的好处<br/>

应用场景： 静态数据成员主要用在各个对象都有相同的某项属性的时候<br/>

实际场景： 存款类中利息（大家的利息都是一样的）应该把利息设为存款类的静态数据成员。 <br/>     


## 3.3 静态成员变量的优势：

第一： 不管定义多少个存款类对象，利息数据成员都共享分配在全局数据区的内存，所以节省存储空间。    <br/>

第二,   一旦利息需要改变时,只要改变一次, 则所有存款类对象的利息全改变过来了;<br/>

静态成员变量对比全局变量：<br/>

（1）静态数据成员没有进入程序的全局名字空间, 因此不存在与程序中其它全局名字冲突的可能性;<br/>

（2）可以实现信息隐藏。静态数据成员可以是 private 成员,而全局变量不能;<br/>

##  3.4 静态成员变量的优点<br/>
（1） 静态数据成员存储在全局数据区<br/>
（2） 静态数据成员定义时要分配空间, 所以不能在类声明中定义<br/>
（3） 静态数据成员和普通数据成员一样遵从 public,protected,private 访问规则;<br/>
（4） 因为静态数据成员在全局数据区分配内存,属于本类的所有对象共享,所以,它不属于特定的类对象在没有产生类对象时其作用域就可见,即在没有产生类的实例时,我们就可以操作它;<br/>

# 四、静态成员函数
静态成员函数为类服务，而非为某一个对象所服务。<br/>

## 4.1 静态成员函数不具有this指针，从此层面上讲静态成员函数无法访问非静态成员函数、非静态成员变量

## 4.2 静态成员函数的特点

出现在类体外的函数不能指定关键字static<br/>

静态成员之间可以互相访问，包括静态成员函数访问静态数据成员和访问静态成员函数<br/>

非静态成员函数可以任意地访问静态成员函数和静态数据成员<br/>

静态成员函数不能访问非静态成员函数和非静态数据成员<br/>

由于没有this指针的额外开销，因此静态成员函数与类的全局函数相比，速度上会有少许的增长<br/>

调用静态成员函数，可以用成员访问操作符(.)和(->)为一个类的对象或指向类对象的指调用静态成员函数<br/>

# 五 assert断言
## 5.1 assert函数
```
1. 函数原型(库函数)
   void assert(int expression);
   如果expression == 0 或者 false，assert会把函数名，源代码文件名、当前行号发送给标准错误stderr，然后调用abort()终止执行

2. assert函数发生在运行时期

3. 所以assert函数通常应用于debug版本中

4. void assert(int expression && "自定义断言字符串");
```
## 5.2 static_assert
```
1. 关键字
  static_assert(bool_constexpr, message);

  bool_constexpr是指布尔常量表达式，这里有两个含义，首先是布尔表达式，这点和assert要求相同。其次需要是常量表达式，常量表达式的意思是表达式的值是可以在编译阶段确定的，比如上面说的sizeof(void*) >= 8 就是一个常量表达式。
 
  message是断言失败时打印的错误提示

2. static_assert 是关键字，在编译期进行检查；
 
   assert为库函数，发生在运行期。
```