一、std::function()和std::bind() 
1.1 可调用对象的统一化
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
1.2 std::function()和std::bind()的作用