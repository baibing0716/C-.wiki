# 智能指针weak_ptr
## 1. 智能指针weak_ptr的来源
    weak_ptr是一种弱引用，指向shared_ptr所管理的对象;------------------解决了shared_ptr循环引用的问题

   为配合 shared_ptr 而引入的一种智能指针来协助 shared_ptr 工作, 它只可以从一个 shared_ptr 或另一个 weak_ptr 对象构造。

   弱指针存在的意义在于，在使用客户对象的时候，如果客户对象已经销毁了依然可以引用客户对象而不至于崩溃。弱引用指针在使用客户对象时需要转成shared_ptr,如果客户对象删除了，会提示失败
## 2. 智能指针的weak_ptr特点
   1) **其weak_ptr的构造和析构不会引起引用计数的增加或减少。**
   2) 没有重载*与->操作符，因此不能使用这两个操作符
   3) 可以使用lock()函数来获得一个可用的shared_ptr对象，然后再使用expired检测资源是否到期
## 3. 弱指针的使用
   ### 3.1 weak_ptr的构造
```
   weak_ptr wp1;                    //定义空的弱指针
   weak_ptr wp2(sp1);               //使用共享指针sp1来构造弱指针wp2
   wp1 = sp1;                       //通过赋值构造将sp1赋值给wp1
```
### 3.2 weak_ptr获取引用计数
```
wp1.use_count();
```
### 3.3 weak_ptr不能使用*和->操作符
```
(*wp1).setAMember(sp1);            //ERR  ××××××  
wp1->setAMember(sp1);              //ERR  ××××××
```
### 3.4 weak_ptr在必要的时候通过lock转换成shared_ptr
```
shared_ptr<B> spb;
spb = wp1.lock();                 //通过wp(weak_ptr)调用lock函数转化为共享(shared_ptr)指针
// ......然后用spb
spb = nullptr;                    //然后将spb置为空
```
## 4. 整体的应用
```
shared_ptr<A> sp1(new A());
shared_ptr<B> sp2(new B());

//弱指针的引入
weak_ptr<B> wp1;                //定义空的弱指针
weak_ptr<B> wp2(sp2);           //通过sp2来构造wp2
wp1 = sp2;                      //通过赋值来构造wp1

cout << "[shared_ptr]sp2.use_count() = " << sp2.use_count() << endl;
cout << "[weak_ptr]wp2.use_count() = " << wp2.use_count() << endl;

(*wp1).setAMember(sp1);        //ERR  ××××××  
wp1->setAMember(sp1);          //ERR  ××××××

shared_ptr<B> spb;
spb = wp1.lock();              //通过wp1(weak_ptr)调用lock函数转化为共享(shared_ptr)指针
// ......
// 用spb来完成一些函数的调用等，最后必须将spb置为空
cout << "[weak_ptr]wp1.use_count() = " << wp1.use_count() << endl;
spb = nullptr;                //然后将spb置为空

```
## 5. weak_ptr托管对象数量的判断
### 5.1 通过wp.use_count()判断或者获取
### 5.2 通过wp.expired()函数判断当前weak_ptr智能指针是否还有托管的对象，有则返回false，无则返回true
```
weak_ptr<int> g_wp1;
void fun()
{
   if(!g_wp1.expired())
   {
      cout << "[weak_ptr]g_wp1 is valid!" << endl;
      return;
   }
   cout << "[weak_ptr]g_wp1 is expire and invalid!" << endl;

   return;
}
void test()
{
    auto sp1 = make_shared<int>(42);
    g_wp1 = sp1;
    fun();
    cout << "first time call fun()" << endl;
   
}
int main()
{
    test();
    fun();
    return 0;
}
```
输出结果：<br/>
[weak_ptr]g_wp1 is valid!<br/>
first time call fun()<br/>
[weak_ptr]g_wp1 is expire and invalid!<br/>

<hr/>

# 智能指针weak_ptr对shared_ptr的改进体现
```
class B;

class A {
public:
    A() {
        cout << "AAA : construct func"  <<endl; 
    }
    ~A() {
        cout << "AAA : destruct func"  <<endl; 
    } 
    void setBMember(shared_ptr<B> b) {
        this->m_b = b;
        //必要的时候 将m_b转化为一个shared_ptr
        shared_ptr<B> sptemp;
        sptemp = this->m_b.lock();
 
        cout << "weak_ptr convert shared_ptr call use_count() res = " << sptemp.use_count() << endl;
        sptemp = nullptr;
    }
private:
    weak_ptr<B> m_b;
};

class B {
public:
    B() {
        cout << "BBB : construct func"  <<endl; 
    }
    ~B() {
        cout << "BBB : destruct func"  <<endl; 
    } 
    void setAMember(shared_ptr<A> a) {
        this->m_a = a;                                  //将shared_ptr赋值给weak_ptr

    }
private:
    shared_ptr<A> m_a;
};

void useTrap()
{
    shared_ptr<A> spa(new A());
    shared_ptr<B> spb(new B());
  
    //陷阱用法
    spa->setBMember(spb);
    spb->setAMember(spa);
    
    cout << "spa.usecount() = " << spa.use_count() << endl;
    cout << "spb.usecount() = " << spb.use_count() << endl;
    //此时spa、spb的引用计数均为1
}

int main()
{
    useTrap();
    system("pause");
    return 0;
}
```

输出结果：<br/>
AAA : construct func<br/>
BBB : construct func<br/>
weak_ptr convert shared_ptr call use_count() res = 3<br/>
spa.usecount() = 2<br/>
spb.usecount() = 1<br/>
BBB : destruct func<br/>
AAA : destruct func<br/>

**结论分析：<br/>**
**当两个类相互包含对方类的shared_ptr的时候，其中一个类中成员变量必须使用weak_ptr否则易造成内存泄漏<br/>**
<hr/>
 
# weak_ptr模板类的使用注意点
```
(1) 创建weak_ptr必须用shared_ptr来进行初始化

(2) 由于对象可能不存在，因此使用weak_ptr时不能用weak_ptr直接访问对象，必须调用lock

    w.lock()     成功返回 shared_ptr对象 失败 返回nullptr
    w.expired()  成功返回 true           失败 返回false       true: w.use_count()返回引用计数 > 0   false w.use_count()返回引用计数 = 0
```