# 一、可变参数
## 1.1 可变参数在C语言中应用为【可变参数的函数】和【可变参数的宏】
```
#include <stdarg.h>

【可变参数的函数】
void printf(const char* format, ...);                // 用“...”定义可变参数函数

【可变参数的宏】

va_arg: 用于获取下一个可变参数

va_start:开始使用可变参数列表

va_list: 可变参数列表

va_end:结束使用可变参数列表

void va_start(va_list ap, last);
解释： va_start()宏初始化ap，供va_arg()和va_end()后续使用，必须首先调用；
      参数last是变量参数列表之前的最后一个参数的名称，即调用函数知道类型的最后一个参数。
      由于此参数的地址可以在va_start()宏中使用，因此不应将其声明为寄存器变量、函数或数组类型。

type va_arg(va_list ap, type);
解释：va_arg()宏扩展为具有调用中下一个参数的类型和值的表达式。
参数ap是由va_start()初始化的va_list ap。对va_arg()的每次调用都会修改ap，以便下一次调用返回下一个参数。
参数type是指定的类型名称，以便只需在type中添加*即可获得指向具有指定类型的对象的指针的类型。
在va_start()宏之后首次使用va_arg()宏，将返回最后一个之后的参数。连续调用返回其余参数的值。
如果没有下一个参数，或者如果类型与实际下一个参数的类型不兼容（根据默认参数提升升级），则将发生随机错误。
如果ap传递给使用va_arg（ap，类型）的函数，则在该函数返回后ap的值将未定义。

void va_end(va_list ap);
解释：对va_start()的每次调用都必须与同一函数中对va_end()的相应调用相匹配。
调用va_end(ap)后，变量ap未定义。列表的多次遍历，每个遍历都由va_start()和va_end()括号括起来是可能的。va_end()可以是宏或函数。

void va_copy(va_list dest, va_list src);

【例子1】
void  foo(char *fmt, ...)
{
    va_list ap;
    int d;
    char c, *s;

    va_start(ap, fmt);
    while (*fmt) {
       switch (*fmt++) {
       case 's':              /* string */
           s = va_arg(ap, char *);
           printf("string %s\n", s);
           break;
       case 'd':              /* int */
           d = va_arg(ap, int);
           printf("int %d\n", d);
           break;
       case 'c':              /* char */
           /* need a cast here since va_arg only
              takes fully promoted types */
           c = (char) va_arg(ap, int);
           printf("char %c\n", c);
           break;
        }
    }
    va_end(ap);
}       
【例子2】
//【默认规则】 自定义参数max, 可变参数...在函数中同时出现，可变参数放在形参列表的末尾; 否则可能会出现编译问题
void vout(int max, ...)                     // ... 用va_list定义的ap变量替换
{
     va_list ap;
     int index = 0;
     char* days[7];
     va_start(ap, max);                    // 解析参数从右----->左顺序
     while (index < max) {
         days[index] = va_arg(ap, char*);
         printf("Day: %s\t", days[index++]);
     }
     printf("\n");
     va_end(ap);
}
int main()
{
    vout(3, "Sat", "Sun", "Mon");
    vout(5, "Mon", "Tues", "Wed", "Thurs", "Fri");
}

【预定义标识符__VA_ARGS__】
解释： __VA_ARGS__ 表示的是“...”位置所有的参数
#define DEBUG_ERROR 1              // 1也可以省略
#ifdef DEBUG_ERROR
#define QLGOE(x, ...) AFLOGE("%s() %d:" x "", __FUNCTION__, __LINE__, ##__VA_ARGS__);
#else
#define QLGOE(x, ...)
#endif

普遍的用法：
#if Q_DEBUG
#define QLGOI(x, ...) AFLOGI("%s() %d:" x "", __FUNCTION__, __LINE__, ##__VA_ARGS__);
#else
QLGOE(x, ...)
#endif
```
## 1.2 可变参数在CPP语言中应用为【Initializer_list】和【可变参数的函数模板】
```
【Initializer_list】本质是一个模板，通常用于（1）函数声明的时候 （2）表示其函数的参数可变参数列表 （3）通过迭代器进行访问

头文件：#include <initializer_list>

【示例1】
class Point
{
public:
     Point(const initializer_list<int>& valist) : arr(valist) {}        // Point类的构造函数参数为可变参数 通过vector<int>数组进行初始化
     void display()
     {
         for (const auto& num: arr) {
            cout << num << "/t";
         }
         cout << endl;
     }
private:
   vector<int> arr;
}
【示例2】
template<typename... Args>
void print(Args... arg)
{
     initializer_list<int> {
         ([&]{cout << arg << "\t"; }(), 0)...           //可变参数模板initializer_list结合lambada表达式
     };
}
```

# 二、 可变参数模板

可变参数模板的作用： 支持任意类型、任意个数的参数的函数模板或者类模板

可变参数模板中对可变参数列表别称：参数包

模板又分为类模板、函数模板： 所以参数包又划分为 函数参数包、类模板参数包

<hr/>

# 1. 无论是类模板还是函数模板，可以接收任意个数、任意类别的模板参数，同时也不需要在定义时将参数的个数固定
```
类模板的参数包：
(1) template<typename... Args>                           //可以接收任意多个参数 0 --- n
    Class Magic;
(2) tempalte<typename Arg1, typename... Args>            // 至少传入一个参数 
    Class Magic;

函数参数包示例：
    template<typename... Args>                          // Args代表模板与函数变长参数集合---参数包
    void printf(const std::string& str, Args... arg);
```
# 2. 求取不定长参数的个数 sizeof...(args)
```
template<typename... Args>
void Magic(Args... args)
{
   cout << sizeof...(args) << endl;
}
```
# 3. 递归遍历变长参数模板
```
//(I) 递归终止的调用函数
template<typename T>
void print(T val)
{
   cout << val << endl;
}

//(II) 递归函数
template<typename T, typename... Args>
void print(T val, Args... args)
{
   cout << val << endl;
   print(args...);
}
// (III) 万能模板
template<typename... Args>
void printAll(Args&& ... args)
{
    print(std::forward<Args>(args) ...);
}
int main()
{
   printAll(1, 2, "123", 1.1);
   return 0;
}

输出结果：
1
2
123
1.1

解释：
（1）只有II的情况下，调用报错； 第一次递归调用时解析参数包中的一个实参，然后递归调用参数包的其余实参，若没有递归调用函数，则无限循环，因此需要定义一个非可变参数的普通函数或者非可变参数的参数模板来结束递归；

（2）I和II同时存在时OK的

（3）特殊情况 当II的可变参数的函数模板为如下的时候，即不包含typename T的时候，可以不定义递归终止函数
template<typename... Args>
void print(Args... args)
```
# 4. C++17支持的变参模板展开
```
// 通过constexpr (sizeof...(args) > 0)来判断是否结束了递归调用，不需要再写递归结束的函数
template<typename T, typename... Args>
void print(T t, Args... args)
{
    cout << t << endl;     //先输出第一个参数
    if constexpr (sizeof...(args) > 0) { // 判断参数个数 > 0
        print(args...);    // 递归调用
    }
}
```
# 三、 C语言中由宏引入可变参数模板
## 3.1 宏的解释
```
#             用来将【参数】转化为【字符串】                  【而非参数的值】

##            用来将带【参数】的宏定义中两个子串(token)连接起来，形成一个新子串；  【而非参数的值】

              但它不可以是第一个或者最后一个子串。所谓的子串(token)就是指编译器能够识别的最小语法.

__VA_ARGS__   可变参数列表                                                       

##__VA_ARGS__ 无参数时去掉前面“,”,否则当不传入参数时会报错
```
## 3.2 如何求可变参数的字节数
```
void test(const char* filename, long linenumber, const char* fmt, ...)
{
    va_list valist;
    va_start(valist, fmt);
    int size = vsnprintf(NULL, 0, fmt, valist);                  // size 表示后半部分 fmt格式的...可变参数所占的字节数
    va_end(valist);

    if (size > 0) {
        char* buff = new char[size + 1];
        va_start(valist, fmt);
        size = vsnprintf(buff, size + 1, fmt, valist);          // 将可变参数 存放到buff中 
        va_end(valist);
        buff[size] = '\0';
        delete buff;
        buff = NULL;
    }
}
```
## 3.3 对于以上的宏验证示例
```
----------------------------------------------验证#-----------------------------------------------
#define LOG(x)         printf("%s----->%d\r\n", #x, x)

int a = 10;
LOG(a);                # 输出 a----->10
----------------------------------------------验证#-----------------------------------------------
----------------------------------------------验证##----------------------------------------------
#define LOG(x)         out_##x()

void test_1() 
{
    printf("test_1 func.\r\n");
}

void test_2() 
{
    printf("test_1 func.\r\n");
}

LOG(1);                # 输出 test_1 func.      不能写成 a = 1; LOG(a);   XXXXXX  原因： LOG(a) 预处理之后 test_a()没有此函数
----------------------------------------------验证##----------------------------------------------
-------------------------------------------__VA_ARGS__--------------------------------------------
#define LOGV(...)       printf(__VA_ARGS__);                       

int a=10,b=11;

LOGV("a=%d--b=%d\r\n",a,b);  //测试可变参
-------------------------------------------__VA_ARGS__--------------------------------------------
```
## 3.4 实际应用
```
#define LOG(module_str, msg, ...) printf("["module_str"][%s][%d] "msg"", __FUNCTION__, __LINE__, ##__VA_ARGS__)

如果去掉##__VA_ARGS__前面的##报错如下：
expected expression before ‘)’ token
```
## 3.5 总结
```
#define LOGV(...)       printf(__VA_ARGS__);                 

                       针对格式：LOGV(“123\r\n”) 或 LOGV(“%d–%d\r\n”,a,b);

#define LOG( msg, ...) printf("[%s][%d] "msg"", __FUNCTION__, __LINE__,##__VA_ARGS__）

                       针对格式：同上 但增加了函数名、行号打印

#define LOG( msg, ...) printf("[%s][%d] "msg"", __FUNCTION__, __LINE__, __VA_ARGS__）                # 去掉【##__VA_ARGS__的##】

                       【只针对格式：LOGV(“%d–%d\r\n”,a,b);】
```