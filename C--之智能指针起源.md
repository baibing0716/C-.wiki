
# 智能指针作用
## 一 智能指针产生的背景
### 1.1 智能指针就是帮我们C++程序员管理动态分配的内存的，它会帮助我们自动释放new出来的内存，从而**避免内存泄漏！**
```
//此种情形还易检查
void fun() {
     string *str = new string("test");
     return;
}
//主动new或malloc之后，在此后经历种种操作，有可能中途直接退出，而未释放内存
void fun() {
    string *str = new string("test");
    //此处省略......行code
    if(1)
        return;
     delete str;
    return;
}
```
### 1.2 智能指针的引入 
```
class Demo {
public:
   Demo() {
       cout << "construct fun" << endl;
   }
   ~Demo(){
       cout << "destruct fun" << endl;
   }
   int GetCnt(Demo *this) {
       return this->m_cnt;
   }
private:
   int m_cnt = 22;
};
int main()
{
    Demo* d1 = new Demo();
    auto_ptr<Demo *> d2 = new Demo();
    cout << "normal pointer: d1->m_cnt =" << d1->m_cnt << endl;
    cout << "intelligence pointer: d2->m_cnt =" << d2->m_cnt << endl;
}
```
输出结果:<br>
construct fun<br>
construct fun<br>
2<br>
2<br>
destruct fun<br>
<hr/>
结果分析：<br>
对于普通指针而言如上d1并不会调用类的析构函数, 所以d1申请的内存未被释放，造成内存泄漏<br>
对于智能指针而言如上d2在程序结束会自动调用类的析构函数,所以d2申请的内存已被回收<br>
<hr/>

###  1.3 智能指针所包含的头文件 
#include \<memory\>
###  1.4 智能指针介绍
      auto_ptr 是c++ 98定义的智能指针模板，其定义了管理指针的对象，可以将new 获得（直接或间接）的地址赋给这种对象。-----目前已被弃用
      C++11引入的新的智能指针：unique_ptr、shared_ptr、weak_ptr
###  1.5 智能指针用法及实例
```
用法：auto_ptr<类型> 变量名(new 类型)
实例：
auto_ptr<string> str(new string("helloworld"));
auto_ptr<vector<int>> av(new vector<int>());
auto_ptr<int> array(new int[10])
```
###  1.6 智能指针实现的本质
将智能指针封装为一个智能指针模板类的成员变量,当模板类实例化调用构造函数，实例化对象生命周期结束之后，就会调用其析构函数，而该析构函数中包含其指针成员变量的销毁<br/>
**将指针作为一个成员变量，当外部申明为一个auto_ptr<>模板对象时，本质就是一个其模板对象就是一个局部变量，局部变量随着程序结束，生命周期随之结束，其指针变量也会随着释放。这就是智能指针的本质。**<br/>
(1) version 1.0.0
```
template<typename T>
class my_auto_ptr{
public:
   my_auto_ptr(T *auto_ptr):m_auto_ptr(auto_ptr){}
   ~my_auto_ptr() {
        cout << "has called" << endl;
        delete m_auto_ptr;
    }
public:
   T *m_auto_ptr;                                        
};

int main()
{
    my_auto_ptr<int> demo1(new int(88));
    int *test = new int(88);
    cout << "demo1 val = " << *demo1.m_auto_ptr << endl;
    cout << "test val = " << *test << endl;
    //正确的做法应该
    delete test;
    return 0;
}
```
输出结果：<br/>
demo1 val = 88 <br/>
test val = 88 <br/>
has called <br/>
<hr/>
结果分析：
自定义的my_auto_ptr模板类智能指针会自动调用析构函数来释放内存;
test指针必须在程序结束的时候手动释放;
<hr/>

(2) version_1.2.0 <br/>
相较于版本1.1.0而言可以将智能指针像普通指针一样用 <br/>
```
template<typename T>
class my_auto_ptr{
public:
   my_auto_ptr(T *auto_ptr):m_auto_ptr(auto_ptr){}
   ~my_auto_ptr() {
        cout << "has called" << endl;
        delete m_auto_ptr;
    }
    //重载解指针操作符 *
    T& operator*() { 
        return *m_auto_ptr;
    }
    //重载操作符 ->
    T* operator->() { 
        return m_auto_ptr;
    }
public:
   T *m_auto_ptr;
};
typedef struct test
{
    void fun()
    {
        cout << "test program" << endl;
    }
}TEST;
int main()
{
    my_auto_ptr<int> demo1(new int(88));  //等价于 int *demo1 = new int(88);
    int num = *demo1;                     //可以将*demo1作为一个右值进行赋值
    cout << "*demo1 = " << *demo1 << endl;
    cout << "num = " << num << endl;

    //以下的语句等价于 TEST *demo2 = new TEST(); <<=====>> TEST *demo2 = new TEST; (仅限于无参构造)
    my_auto_ptr<TEST> demo2(new TEST()); //my_auto_ptr<TEST> demo2(new TEST); 不加括号也是可以的 (仅限于无参构造)
    demo2->fun();

    return 0;
}
```
输出结果：<br/>
*demo1 = 88<br/>
num = 88<br/>
test program<br/>
has called<br/>
has called<br/>
<hr/>
结果分析：<br/>
自定义的my_auto_ptr模板类智能指针会自动调用析构函数来释放内存;<br/>
可以通过操作符->调用函数, 也可以通过*解指针获取指针内容;<br/>
<hr/>

(3) version1.3.0 <br/>
```
template<typename T>
class my_auto_ptr{
public:
    //禁止隐式的类型转换
   explicit my_auto_ptr(T *auto_ptr):m_auto_ptr(auto_ptr){}
   ~my_auto_ptr() {
        cout << "has called" << endl;
        delete m_auto_ptr;
    }
    //重载解指针操作符 *
    T& operator*() { 
        return *m_auto_ptr;
    }
    //重载操作符 ->
    T* operator->() { 
        return m_auto_ptr;
    }
    //拷贝构造函数 
    my_auto_ptr(my_auto_ptr &mp) {
        m_auto_ptr = mp.GetPtr();  //所有权转移给新的对象mp
    }
    //移动赋值操作符重载
    my_auto_ptr& operator=(my_auto_ptr& mp) {
        if (mp != *this) {
            delete m_auto_ptr;
            m_auto_ptr = mp.GetPtr();
        }
        return *this;
    }
    //智能指针三个函数之一 所有权转移函数或者理解为托管给mp
    void reset(T *mp) {
        if (mp != m_auto_ptr) {
            delete m_auto_ptr;
            m_auto_ptr = mp;
        }

    }
private:
   T* m_auto_ptr;
   T* GetPtr() {
       T *tmp = m_auto_ptr;
       m_auto_ptr = 0;    //将原指针置为空，原指针相当于失效，所有权转移
       return tmp;
   }
};
typedef struct test
{
    int age;
    test(int a) : age(a) {};
}TEST;
int main()
{
    my_auto_ptr<TEST> demo1(new TEST(25));
    int num = demo1->age;
    cout << "demo1 num = "<< num << " " << __LINE__ << endl;
    //对于auto_ptr拷贝构造函数执行会导致所有权的转移
    my_auto_ptr<TEST> demo2(demo1);
    //num = demo1->age;  该处会出错.因为把demo1复制给demo2后,它自己本身相当于失效了
    //通过demo2访问是OK的
    num = demo2->age; 
    cout << "demo2 num = "<< num << " " << __LINE__ << endl;

    my_auto_ptr<TEST> demo3 = demo2;
    //num3 = demo2->age; 该处也出错 此时demo2也失效了
    num = demo3->age;
    cout << "demo3 num = "<< num << " "  << __LINE__ << endl;
//注释第一部分
#if 0  
    //错误示例
    num = demo2->age;
    cout << "demo2 num = "<< num << " " << __LINE__<< endl;
#endif
    TEST *t = new TEST(88);
    //demo3将所有权托管给test指针
    demo3.reset(t);
    num = t->age; 
    cout << "after reset num = "<< num << " " << __LINE__ << endl;

    //错误示例
    num = demo3->age;
    cout << "demo3 num = "<< num << " " << __LINE__ << endl;
    
    return 0;
}
未注释输出结果：<br/>
demo1 num = 25 59 <br/>
demo2 num = 25 65 <br/>
demo3 num = 25 70 <br/>
注释之后输出结果:<br/>
demo1 num = 25 59<br/>
demo2 num = 25 65<br/>
demo3 num = 25 70<br/>
after reset num = 88 81<br/>
demo3 num = 88 85<br/>
has called<br/>
has called<br/>
has called<br/>
```