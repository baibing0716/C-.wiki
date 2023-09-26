# 一、std::function<>和std::bind() 
## 1.1 可调用对象的统一化
```
普通函数：
int add(int a, int b)
{
    return a + b;
}


Lambda表达式:
auto Lambda_add = [](int a, int b)
{
    return a + b; 
}

函数对象类:
struct divide
{
   int operator()(int denominator, int divisor)
   {
       return denominator/divisor;                 //分母 除数
   }
};

函数对象的模板表达式
template <typename T>
struct divide
{
   T operator()(T denominator, T divisor)
   {
       return denominator/divisor;                 //分母 除数
   }
};

模板函数
template <typename T>
T minus(T a, T b)
{
   return a - b;
}

类静态成员函数
class Math 
{
public:
    static int add(int i, int j)
    {
        return i + j;
    }
};
类静态成员模板函数
class Math 
{
public:
    template<typename T>
    static T add(T i, T j)
    {
        return i + j;
    }
};

普通类成员函数------通常需要与bind一起结合使用
class Math 
{
public:
    int add(int i, int j)
    {
        return i + j;
    }
};

int main()
{
   Math m;
   function<int(int, int)> f = bind(&Math::add, &m, placeholders::_1, placeholders::_2);
   int res = f(1, 2);
}

普通类成员模板函数------通常需要与bind一起结合使用
class Math 
{
public:
    template<typename T>
    T add(T i, T j)
    {
        return i + j;
    }
};

int main()
{
   Math m;
   function<int(int, int)> f = bind(&Math::add<int>, &m, placeholders::_1, placeholders::_2);
   int res = f(1, 2);
}
```
## 1.2 std::function<>和std::bind()的作用
### 1.2.1 std::function<>的作用
```
std::function<int (int, int)> first  = add;          //包装普通函数 int res = first(1, 2);
std::function<int (int, int)> second = Lambda_add;  //Lambda表达式  
std::function<int (int, int)> third  = divide();    //对象类表达式 
std::function<int (int, int)> third_2 = divide<int>();
std::function<int (int, int)> forth  = minus<int>;  // 模板函数        int res = forth(1, 2);
std::function<int (int, int)> fifth  = &Math::add;  // 类静态成员函数  int res = fifth(1, 2);
std::function<int (int, int)> fifth_2 = &Math::add<int>;  // 类静态成员函数  int res = fifth(1, 2);
```
std::function名称定义可调用对象包装器<br/>

 (1)本质是一个类模板<br/>

 (2)可以容纳除了**类成员函数指针之外**的所有可调用对象<br/>

 (3)它可以用统一的方式处理函数、函数对象、函数指针<br/>

 (4)**并允许保存和延迟它们的执行**。<br/>

### 1.2.2 std::function<>的格式
定义格式 std::function<函数类型>

### 1.2.3 std::function可以取代函数指针的作用，因为它可以延迟函数的执行，特别适合作为回调函数使用。它比普通函数指针更加的灵活和便利。

# 2 std::bind()

## 2.1 std::bind()背景

解释：std::function<函数类型>将同样的函数类型进行归一化<br/>

std::bind()是针对std::function<函数类型>归一化函数之后函数适配器<br/>

使得可调用对象与参数进行绑定, 生成一个新的可调用对象来“适应”原对象的参数列表<br/>

然后其绑定后结果也可以使用std::function<函数类型>来进行保存<br/>

## 2.2 std::bind()作用

(1) 将可调用对象和其参数绑定成一个防函数 <br/>

(2) 只绑定部分参数，减少可调用对象传入的参数<br/>

## 2.3 std::bind()示例

```
2.3.1 std::bind绑定普通函数

double my_divide (double x, double y) {return x/y;}

auto fn_half = std::bind (my_divide,_1,2);               //仿函数

std::cout << fn_half(10) << '\n';                        // 5

bind的第一个参数是函数名，普通函数做实参时，会隐式转换成函数指针

因此std::bind (my_divide,_1,2)等价于std::bind (&my_divide,_1,2)

_1表示占位符，位于<functional>中，std::placeholders::_1

```

```
2.3.2 std::bind绑定一个成员函数
struct Foo {
    void print_sum(int n1, int n2)
    {
        std::cout << n1+n2 << '\n';
    }
    int data = 10;
};
int main() 
{
    Foo foo;
    auto f = std::bind(&Foo::print_sum, &foo, 95, std::placeholders::_1);
    f(5); // 100
}
bind绑定类成员函数时，第一个参数表示对象的成员函数的指针【&Foo::print_sum】，第二个参数表示对象的地址【&foo】

必须显示的指定&Foo::print_sum，因为编译器不会将对象的成员函数隐式转换成函数指针，所以必须在Foo::print_sum前添加&

使用对象成员函数的指针时，必须要知道该指针属于哪个对象，因此第二个参数为对象的地址 &foo；
```

```
2.3.3 绑定一个引用参数
默认情况下，bind的那些不是占位符的参数被拷贝到bind返回的可调用对象中。但是，与lambda类似，有时对有些绑定的参数希望以引用的方式传递，或是要绑定参数的类型无法拷贝。

#include <iostream>
#include <functional>
#include <vector>
#include <algorithm>
#include <sstream>
using namespace std::placeholders;
using namespace std;

ostream & print(ostream &os, const string& s, char c)
{
    os << s << c;
    return os;
}

int main()
{
    vector<string> words{"helo", "world", "this", "is", "C++11"};
    ostringstream os;
    char c = ' ';
    for_each(words.begin(), words.end(), 
                   [&os, c](const string & s){os << s << c;} );
    cout << os.str() << endl;

    ostringstream os1;
    // ostream不能拷贝，若希望传递给bind一个对象，
    // 而不拷贝它，就必须使用标准库提供的ref函数
    for_each(words.begin(), words.end(),
                   bind(print, ref(os1), _1, c));
    cout << os1.str() << endl;
}
```

```
2.3.4 指向成员函数的指针
#include <iostream>
struct Foo {
    int value;
    void f() { std::cout << "f(" << this->value << ")\n"; }
    void g() { std::cout << "g(" << this->value << ")\n"; }
};
void apply(Foo* foo1, Foo* foo2, void (Foo::*fun)()) {
    (foo1->*fun)();  // call fun on the object foo1                  
    (foo2->*fun)();  // call fun on the object foo2            
}
int main() {
    Foo foo1{1};
    Foo foo2{2};
    apply(&foo1, &foo2, &Foo::f);                  //指向成员函数的指针
    apply(&foo1, &foo2, &Foo::g);                  //指向成员函数的指针
}
成员函数指针的定义：void (Foo::*fun)()，调用是传递的实参: &Foo::f

fun为类成员函数指针，所以调用是要通过解引用的方式获取成员函数*fun,即(foo1->*fun)()
```
<hr/>

## 3. std::function<>应用实例

3.1 包装普通函数
```
#include <functional>
#include <iostream>
using namespace std;
int g_Minus(int a, int b)
{
    return a - b;
}
int main()
{
    function<int(int, int)> f = g_Minus;    //将普通全局函数包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```

3.2 包装模板函数
```
#include <functional>
#include <iostream>
using namespace std;

template<typename T>
T g_TemplateMinus(T a, T b)
{
    return a - b;
}

int main()
{
    function<int(int, int)> f = g_TemplateMinus<int>;    //将全局模板函数包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```
3.3 包装Lambda表达式
```
#include <functional>
#include <iostream>
using namespace std;

auto g_LambdaMinus = [](int a, int b){return a - b};

int main()
{
    function<int(int, int)> f = g_LambdaMinus;    //将Lambda表达式包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```
3.4 包装类对象
```
3.4.1 非模板的函数对象
#include <functional>
#include <iostream>
using namespace std;
struct Minus
{
    int operator()(int a, int b)
    {
        return a - b;
    }
};


int main()
{
    function<int(int, int)> f = Minus();    //将函数对象包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```
```
3.4.2 模板的函数对象
#include <functional>
#include <iostream>
using namespace std;

template<typename T>
struct TemplateMinus
{
    T operator()(T a, T b)
    {
        return a - b;
    }
};


int main()
{
    function<int(int, int)> f = TemplateMinus<int>();    //将模板函数对象包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```
3.5 包装类内的普通成员函数
```
3.5.1 非模板的函数对象
#include <functional>
#include <iostream>
using namespace std;
class Demo
{
public:
    int Minus(int a, int b)
    {
        return a - b;
    }
};


int main()
{
    Demo d;                                 //先声明对象d
    function<int(int, int)> f = bind(&Demo::Minus, &d, std::placeholders::_1, std::placeholders_2);    //将类内的普通成员函数包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```
```
3.5.2 模板的函数对象
#include <functional>
#include <iostream>
using namespace std;


class TemplateDemo
{
public:
    template<typename T>
    T Minus(T a, T b)
    {
        return a - b;
    }
};


int main()
{
    function<int(int, int)> f = bind(&Demo::Minus<int>, &d, std::placeholders::_1, std::placeholders_2);    //将类内的普通成员函数包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```
3.6 包装类内的静态成员函数
```
3.6.1 非模板的函数对象
#include <functional>
#include <iostream>
using namespace std;
class StaticDemo
{
    static StaticMinus(int a, int b)
    {
        return a - b;
    }
};


int main()
{
    function<int(int, int)> f = &StaticDemo::StaticMinus;    //将静态成员函数对象包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```
```
3.6.2 模板的函数对象
#include <functional>
#include <iostream>
using namespace std;
class StaticTemplateDemo
{
    template<typename T>   
    static T staticTemplateDemo(T a, T b)
    {
        return a - b;
    }
};


int main()
{
    **function<int(int, int)> f = &StaticTemplateDemo::staticTemplateDemo<int>;**    //将静态成员模板函数对象包装成通用格式 并为通用的格式重命名为f
    cout << f(22, 11) << endl;
    return 0;
}
```