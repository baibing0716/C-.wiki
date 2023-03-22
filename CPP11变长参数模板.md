# 1. 无论是类模板还是函数模板，可以接收任意个数、任意类别的模板参数，同时也不需要在定义时将参数的个数固定
```
(1) template<typename... Args>                           //可以接收任意多个参数 0 --- n
    Class Magic;
(2) tempalte<typename Arg1, typename... Args>            // 至少传入一个参数 
    Class Magic;
eg:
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
// 递归终止的调用函数
template<typename T>
void print(T val)
{
   cout << val << endl;
}

// 递归函数
template<typename T, typename... Args>
void print(T val, Args... args)
{
   cout << val << endl;
   print(args...);
}

int main()
{
   print(1, 2, "123", 1.1);
   return 0;
}

输出结果：
1
2
123
1.1
```
# 4. C++17支持的变参模板展开
```
template<typename T, typename... Args>
void print(T t, Args... args)
{
    cout << t << endl;     //先输出第一个参数
    if constexpr (sizeof...(args) > 0) { // 判断参数个数 > 0
        print(args...);    // 递归调用
    }
}
```