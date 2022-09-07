# 一、Lambda表达式的前世今生
## 1. 为什么要使用Lambda表达式
（1）匿名性：匿名的定义一个目标函数或者函数对象，不需要额外的再写一个命名函数或者函数对象，以更直接的方式去写函数，可以调高程序的可读性和可维护性。<br/>
（2）简洁性：不要额外的的再写一个函数或者函数对象，避免了代码膨胀或者功能分散。<br/>
（3）闭包性：功能闭包，在需要的时间或者地点实现功能闭包<br/>
## 2. Lambda表达式格式
## ![](https://img-blog.csdnimg.cn/20200328203143871.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3UwMTAxNzMzMDY=,size_16,color_FFFFFF,t_70)

Lambda表达式必须包含
[] 捕获列表
{} 函数体
```
auto lambda = []{return 42;};
cout << lambda() << endl;
```

### 2.1 Lambda表达式6个组成部件的介绍
#### 2.1.1 [] 捕获列表 = & this a &a
```
　　 []:什么也不捕获

　　 [=]: 按值的方式捕获所有变量

　　 [&]: 按引用方式捕获所有变量

　　 [boo]:值捕获 boo 的值

　　 [=, &a]: 按值捕获所有局部变量，按引用捕获变量a。

　　 [=, &a, &b, &c]:同上，

　　 [&, a]：按引用捕获所有局部变量，按值捕获方式捕获 a

　　 [&, a, b, c]：同上

　　 [this]：在成员函数中，直接捕获 this 指针
  
    [*this]: 在成员函数中, 直接捕获this对象

    [x = expr] 带有初始化表达式的捕获 (C++14)

    [args...] 捕获模板参数包，全部按值。

    [&args...] 捕获模板参数包，全部通过引用。

    [...capturedArgs = std::move(args)](){} 通过移动操作符捕获包(C++20)

```
```
根据人们分类方式

（1）隐式捕获
 
        隐式捕获 [&] 或 [=] 
 
        错误捕获
            auto lambda_fun1 = [&, &x]{return x + 1;};                  //XXXXXX
            auto lambda_fun2 = [=,  x]{return x + 1;};                  //XXXXXX 
                
（2）值捕获 引用捕获 混合捕获

        值捕获所有的变量 [=] 

        引用捕获所有变量 [&]

        混合捕获 
            [=, &a, &b, &c] 按值捕获所有局部变量，按引用捕获特定变量a、b、c。

            [&, a, b, c]    按引用捕获所有局部变量，按值捕获特定变量a、b、c。
```
```
[&] 注意点： 如果我们采用引用方式捕获一个变量，就必须确保被引用的对象在lambda执行的时候是存在的
[=] 注意点： 
            (1)采用值捕获的前提是变量可以拷贝。与参数不同，不捕获的变量的值是在lambda创建时拷贝，而不是调用时拷贝
            (2)如果以传值方式捕获外部变量，则在Lambda表达式函数体中不能修改该外部变量的值。
混合捕获 ： 显示捕获的变量必须使用和默认捕获不同的方式捕获
```
#### 2.1.2 () 参数列表
#### 2.1.3 mutable 关键字
```
int a = 0;
auto lambda = [=]()mutable{a = 11; cout << a << endl;};
cout << a << endl;                                             //输出结果： 0
lambda();                                                      //输出结果: 11
return 0;
```
(1)mutable只在lambda表达式内部修改捕获列表方式为值捕获的值（只对）<br/>
(2)值捕获后，在匿名函数中对该值是不能做修改的;<br/>
(3)如果想要做修改，必须加上 mutable 关键字，并且在匿名函数中做的修改结果在函数外是不会生效的；<br/>
#### 2.1.4 ->连接符
#### 2.1.5 返回值类型
(1)对于编译器能自动推导的返回类型，可以省略 return-type，但是如果无法推导的类型，就必须添加上返回类型;<br/>
(2)当函数不止一个return语句时，就需要加上返回类型了。
#### 2.1.6 {}执行体

<hr/>

## 3. Lambda表达式本质
编译器将该Lambda表达式翻译成一个未命名类的未命名对象。该类含有一个重载的函数调用运算符。
```
值捕获本质：
int main()
{
    int a = 10;
    int b = 20;
    auto lambda_fun = [=](const int c)->int{return a + c;};
    int c = lambda_fun(b);
}
class anonymousClass
{
    public:
      anonymousClass(int a):m_var(a){}                               //形参对应要捕获的变量
      //该调用函数【仿函数】的返回值、形参、函数体都与Lambda表达式一致
      int operator()(const int c)
      {
          return a + c;
      }
    private:
      int m_var;                                                     //数据对应值捕获的变量
};
```

结论：<br/>

lambda表达式产生的类不含有默认构造函数、赋值运算符、及默认析构函数。<br/>

因为不含默认构造函数，因此要想使用这个类必须提供一个实参。<br/>

默认情况下，由lambda产生类当中的调用运算符是一个const成员函数。<br/>

所以值捕获的值不能修改。如果加上mutable相当于去掉const。这样上面的很多限制就能讲通了。<br/>

```
引用捕获本质：
int main()
{
    int a = 10;
    int b = 20;
    auto lambda_fun = [&](const int c)->int{return a + c;};
    int c = lambda_fun(b);
}
class anonymousClass
{
    public:
      //该调用函数【仿函数】的返回值、形参、函数体都与Lambda表达式一致
      int operator()(const int c)
      {
          return a + c;
      }
};
```
结论：<br/>

lambda采用引用捕获的方式，编译器可以直接使用该引用而无须在lambda对象产生的类中将其存储为数据成员。<br/>

唯一需要注意的是，变量将由程序负责确保执行时引用的对象确实存在。

# 三、闭包和Lambda表达式的关系

3.1 闭包产生原因：就是变量的作用域范围不同。-------闭包解决了其变量的作用域或者称其生命周期的改变
3.1.1 引入闭包
```
<script>
  //定义函数
  function test() {
      var a = 1;
  }
  //函数执行
  test();
  //函数执行完毕----a就会被释放
</script>
```
3.1.2 
```
<script>
    function test() {
      var a = 22;
      return function() {
        console.log(a);
      }
    }
</script>
结论：
     内部函数引用外部的函数的变量，外部函数执行完毕，作用域也不会删除。从而形成了一种不删除的独立作用域l;
     某一个变量或者对象被引用，因此在回收的时候不会释放它，因为被引用代表着被使用，回收机制不会对正在引用的变量或对象进行回收的;
```