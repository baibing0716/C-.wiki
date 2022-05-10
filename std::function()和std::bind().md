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

上述的三种可调用对象虽然类型，但共享了同一种调用方式:
int (int, int);
```
## 1.2 std::function<>和std::bind()的作用
### 1.2.1 std::function<>的作用
```
std::function<int (int, int)> first  = add;          //包装普通函数
std::function<int (int, int)> second = Lambda_add;  //Lambda表达式
std::function<int (int, int)> third  = divide();    //对象类表达式 
```
std::function名称定义可调用对象包装器<br/>

 (1)本质是一个类模板<br/>

 (2)可以容纳除了**类成员函数指针之外**的所有可调用对象<br/>

 (3)它可以用统一的方式处理函数、函数对象、函数指针<br/>

 (4)**并允许保存和延迟它们的执行**。<br/>

### 1.2.2 std::function<>的格式
定义格式 std::function<函数类型>

### 1.2.3 std::function可以取代函数指针的作用，因为它可以延迟函数的执行，特别适合作为回调函数使用。它比普通函数指针更加的灵活和便利。

## 2 std::bind()
### 2.1 std::bind()背景
解释：std::function<函数类型>将同样的函数类型进行归一化<br/>

std::bind()是针对std::function<函数类型>归一化函数之后函数适配器<br/>

使得可调用对象与参数进行绑定, 生成一个新的可调用对象来“适应”原对象的参数列表<br/>

然后其绑定后结果也可以使用std::function<函数类型>来进行保存<br/>

### 2.2 std::bind()作用

(1) 将可调用对象和其参数绑定成一个防函数 <br/>

(2) 只绑定部分参数，减少可调用对象传入的参数<br/>

### 2.3 std::bind()示例

```
2.3.1 std::bind绑定普通函数
```
double my_divide (double x, double y) {return x/y;}

auto fn_half = std::bind (my_divide,_1,2);               //仿函数

std::cout << fn_half(10) << '\n';                        // 5

bind的第一个参数是函数名，普通函数做实参时，会隐式转换成函数指针

因此std::bind (my_divide,_1,2)等价于std::bind (&my_divide,_1,2)

_1表示占位符，位于<functional>中，std::placeholders::_1；