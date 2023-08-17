# 一、模板
## 1.1 模板最初的设计理念实现STL（C++标准模板库）
```
模板：提供与类型无关的code，提供code复用性；换言之： 让不同的类型code根据模板生成其对应的code；

模板：本身可以想象成一个模子，编译器依据传入的参数类型此模子生成不同的产品;

模板分类：函数模板、类模板

显示指定模板类型时： <>中的数据类型、个数格式与 template<>中的必须保持一致
```
![](http://www.uml.org.cn/c++/images/2022040742.jpg)

# 二、函数模板
## 2.1 函数模板的基本格式
```
// 函数模板的格式
template<typename T1, typename T2, ..., typename Tn>
返回类型 函数名(参数列表)
{
    // 函数体
}
```
## 2.2 函数模板实例化【支持隐式实例化、显示实例化】
```
// 隐式实例化

template <typename T>
T add(const T& l, const T& r)
{
    return l + r;
}

cout << add(20, 30) << endl;         // OK  编译器自动推导为l、r的类型为int    隐式实例化
cout << add(1.3, 2.5) << endl;       // OK  编译器自动推导为l、r的类型为double 隐式实例化

cout << add(20, 1.3) << endl;        // XXXXXX 模板中编译器不会进行类型转换；                

// 显示实例化
cout << add<int>(20, 1.3) << endl;   // 函数名<>指定模板参数的实际类型， 至于<>中类型、类型格式个数与声明的template<>中类型、类型格式个数保持一致
cout << add<double>(20, 1.3) << endl; 

-------------------------------------解决XXXXX函数模板报错的另一种手段---------------------------------
cout << add(20, (int)1.3)  << endl;       // 强制转化
cout << add((double)20, 1.3) << endl;     // 强制转化
```

# 三、类模板
## 3.1 类模板的格式
```
template<typename T1, typename T2, ..., typename Tn>
class 类模板名
{
   // 类内成员声明
};

### 普通类： 类名即类型

### 类模板： 类名<T>才是类型                        
```
## 3.2 类模板【只支持显示指定】
```
// 简单类模板 
-------------------------.h文件--------------------
template<class T, int i> class MyStack
{
    T*  pStack;
    T StackBuffer[i];
    static const int cItems = i * sizeof(T);
public:
    MyStack( void );
    void push( const T item );
    T& pop( void );
};
-------------------------.cpp文件--------------------
template< class T, int i >                                      // T 类型模板参数参数  i 非类型参数 可以设置缺省值
MyStack< T, i >::MyStack( void )
{
};

template< class T, int i > 
void MyStack< T, i >::push( const T item )
{
};

template< class T, int i > 
T& MyStack< T, i >::pop( void )
{
};

// 类模板中成员函数也是函数模板 （类模板 + 成员函数模板）
-------------------------.h文件--------------------
template<typename T>
class X
{
public:
   template<typename U>
   void mf(const U &u);                            ## 成员函数 mf为函数模板
};

-------------------------.cpp文件--------------------
template<typename T> template <typename U>
void X<T>::mf(const U &u)
{
}
```
## 3.3 模板的特化---------在原模板类型基础上，针对特殊类型进行特殊化实现（类模板特化、函数模板特化）
```
// 函数模板特化
template <class T>
int compare(const T& l, const T& r)
{
    if (l < r)
        return 1;
    if (l > r) 
        return -1;
    return 0;
}

// 上述的模板针对char指针比较，char指针比较其实想要比较char指针对应的内容此时就需要一个特化的版本
// 模板特化： （1）必须要有一个基础函数模板 （2）关键字template<>是一个空尖括号<> (3) 函数名<必须指定需要特化类型> (4) 函数形参列表与基础函数模板参数类型保持一致
template<> int compare<char*> (const char* const& l, const char* const& r)
{
    return strcmp(l, r);
}
```
<hr/>

```
// 类模板的特化： 全特化、部分特化（偏特化）
template <class T1, class T2>
class Date
{
public:
    Date()
    {
        cout << "Date<T1, T2>" << endl;
    }
private:
    T1 _d1;
    T2 _d2;
};

// 全特化
template <>
class Date
{
public:
    Date()
    {
        cout << "Date<int, double>" << endl;
    }
private:
    int _d1;
    double _d2;
};

// 部分特化（偏特化）-----参数做了进一步限制
template <class T1, class T2>
class Date <T1*, T2*>
{
public:
    Date()
    {
        cout << "Date<T1*, T2*>" << endl;
    }
private:
}

template <class T1, class T2>
class Date <T1&, T2&>
{
public:
    Date()
    {
        cout << "Date<T1&, T2&>" << endl;
    }
private:
}

template <class T1, class T2>
class Date <T1*, T2&>
{
public:
    Date()
    {
        cout << "Date<T1*, T2&>" << endl;
    }
private:
}
```