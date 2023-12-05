# 智能指针unique_ptr
### 1. unique_ptr来源
背景：由于auto_ptr的缺点,需要技术解决auto_ptr所带来的以下三个问题,引出unique_ptr <br/>
a、复制和赋值会改变资源的所有权，不符合人的直觉。<br/>
b、在 STL 容器中使用auto_ptr存在重大风险，因为容器内的元素必需支持可复制（copy constructable）和可赋值（assignable）。<br/>
c、不支持对象数组的操作<br/>
### 2.unique_ptr特点
a、基于排他所有权模式：两个指针不能指向同一个资源，即独占所指的对象<br/>
b、无法进行左值unique_ptr复制构造，也无法进行左值复制、赋值操作，但允许临时右值赋值构造和赋值<br/>
c、保存指向某个对象的指针，当它本身离开作用域时会自动释放它指向的对象。<br/>
d、在容器中保存指针是安全的<br/>
### 3.对于unique_ptr的特性解释
```
a. 无法进行左值复制赋值操作，但允许临时右值赋值构造和赋值
unique_ptr<string> p1(new string("11111"));
unique_ptr<string> p2(new string("22222"));

cout << "p1 addr = " << p1.get() << endl;
cout << "p2 addr = " << p2.get() << endl;

//错误方案
p1 = p2;                                 //禁止左值赋值
unique_ptr<string> p3(p2);               //禁止左值赋值构造

//以上两种情况可行方案
p1 = std::move(p2);
unique_ptr<string> p3(std::move(p2));
```
<hr/>

b. 在 STL 容器中使用unique_ptr，不允许直接赋值
```
vector<unique_ptr<string>> vec;
unique_ptr<string> p3(new string("33333"));
unique_ptr<string> p4(new string("44444"));

//错误方案
vec.push_back(p3);
vec.push_back(p4);

//正确方案
vec.push_back(std::move(p3));
vec.push_back(std::move(p4));

cout << "vec.at(0) = " << *vec.at(0) << endl;
cout << "vec[1] = " << *vec[1] << endl;

//错误方案
vec[0] = vec[1]; 

//正确方案
vec[0] = std::move(vec[1]);

cout << "vec.at(0) = " << *vec.at(0) << endl;
cout << "vec[1] = " << *vec[1] << endl;
```
<hr/>

c. 支持对象数组的内存管理
```
//会自动调用delete [] 去释放内存
unique_ptr<int []> up(new int [5]);
```
<hr/>

### 4. unique_ptr的用法
**4.1 unique_ptr的构造实例**
```
class Test
{
public:
   Test(){cout << "构造函数" << endl;}
   ~Test(){cout << "析构函数" << endl;}
   void doSth() {
       cout << "do something" << endl;
   }
};
class Destruct
{
public: 
   void operator(Test *t) {
       t->doSth();
       delete t;
   }
};

//unique_ptr<T> t; 表示其为空的unique_ptr, 可以指向其类型为T的对象
unique_ptr<Test> t1;                                              

//unique_ptr<T> t(new T()); 定义unique_ptr, 同时指向类型为T的对象       
unique_ptr<Test> t2(new Test());                                        # 这段code分配内存          

unique_ptr<Test> tt = make_unique<Test>();                              # 缺点：(1) Test类的构造函数必须是public, 否则无法使用make_unique  (2)对象内存无法回收 针对weak_ptr

                                                                        # 优点：（1）分配一次内存不论是make_unique还是make_shared  （2）发送异常时安全

//unique_ptr<T[]> t; 表示其为空的unique_ptr, 可以指向其类型为T[]的对象
unique_ptr<int[]> t3;

//unique_ptr<T[]> t; 定义为unique_ptr, 同时指向其类型为T[]的对象
unique_ptr<int[]> t4(new int[6]);

//unique_ptr<Test, Destruct> t; 定义为空的unique_ptr, 接收一个D类型的删除器, 并用D释放内存
unique_ptr<Test, Destruct> t5;

//unique_ptr<Test, Destruct> t(new Test()); 定义unique_ptr, 同时指向类型为T的对象, 接收一个D类型的删除器, 并用D释放内存
unique_ptr<Test, Destruct> t6(new Test());
```
**4.2 赋值语句**
```
unique_ptr<Test> t7(new Test);
unique_ptr<Test> t8(new Test);

t7 = std::move(t8);               //必须使用移动语义，t7的内存释放，t8的内存托管给t7
t7->doSth();
```
**4.3 主动释放对象**
```
unique_ptr<Test> t9(new Test);
//主动释放对象的两种方式 reset()函数不添加参数表示解除对象的所有权  t.reset(参数) t的所有权重置为参数对应地址
t9 = NULL;        //或 t9 = nullptr
t9.reset();       //解除所有权
```
**4.4 放弃对象的所有权**
```
//t9放弃对象的所有权 所有权转移给t10
Test *t10 = t9.release();   
t10.release();              // XXXXX t10不仅不会释放内存，而且会丢失指针
delete(t10);                // 正确释放t10的内存
```
**4.5 重置对象的所有权**
```
t9.reset(new Test);
```
### 5. unique_ptr和auto_ptr的弊端（排他性），从而引出shared_ptr
```
unique_ptr<string> p1;
string *str = new string("hello world");

if(p1.reset(str))                         //p1接管了str的所有权
{
   unique_ptr<string> p2;
   p2.reset(str);                         //p1内存地址被释放，p2接管了str的所有权
}
cout << "*str = " << *p1 << endl;         //ERROR 
cout << "print p1.get() = " << p1.get() << endl;  //p1的地址为0x00000000
```
# 5. std::move与std::forward

## 5.1  std::move的定义和背景

std::move是无条件的将实参强制转换成右值，而std::forward则在某个特定条件下才执行同一个强制类型转换。<br/>

std::move并不进行任何移动，std::forward也不进行任何转发，本质两个是模板函数，是编译期行为，它们在编译期都仅仅是强制类型转换而已。

移动语义： 本质是所有权的转移，减少对象的复制，更加高效

右值引用：它使定位右值的内存位置成为了可能，你甚至可以定义指针指向这片内存。

```
std::move的源码
template <typename __Tp>
constexpr typename std::remove_reference<__Tp>::type&& move(__Tp&& __t) noexcept
{
   return static_cast<typename std::remove_reference<__Tp>::type&&> (__t);
}

//解释如下
typename std::remove_reference<__Tp>::type&& 整体为函数的返回值类型  参数类型为__Tp&& 为万能引用类型 参数为__t<br/>

constexpr、noexcept为修饰符<br/>
```
```
std::foward的源码
template <typename __Tp>
constexpr __Tp&& foward(typename std::remove_reference<__Tp>::type& __t) noexcept
{
   return static_cast<__Tp&&>(__t);
}

template <typename __Tp>
constexpr __Tp&& foward(typename std::remove_reference<__Tp>::type&& __t) noexcept
{
   static_assert(!std::is_lvalue_reference<__Tp>::value, "template argument" "substitute __Tp is lvalue reference");
   return static_cast<__Tp&&>(__t);
}

//解释如下 
返回值类型：constexpr __Tp&& 
参数类型：typename std::remove_reference<__Tp>::type&& 
参数：__t
返回值值类型通过static_cast进行转化
```
## 5.2 std::remove_reference
引用移除
```
引用移除的规则
  A& & 折叠成 A&
  A& && 折叠成 A&
  A&& & 折叠成 A&
  A&& && 折叠成 A&&
```
## 5.3 万能引用
```
template <typename T>
void function(T&& param);        //param就是一个万能引用

auto&& a = b;                    //a就是一个万能引用
```
# 6. unique_ptr不能拷贝、复制，但可以作为函数的参数和返回值
```
unique_ptr<int> clone1(int p) 
{
    return unique_ptr<int>(new int(p));
}

unique_ptr<int> clone2(int p) 
{
    unique_ptr<int> ret(new int(p));
    return ret;
}
```