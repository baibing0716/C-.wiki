# 智能指针shared_ptr
### 1. shared_ptr的作用：
  允许多个指针指向同一个对象,所有的智能指针都是模板类，创建的时候必须提供类型
```
shared_ptr 和 unique_ptr的共有操作：

  shared_ptr<T> sp、unique_ptr<int>up 空智能指针，指向类型为T的对象
 
  p 将p用作一个条件判断，若p指向一个对象，则为true

  *p 解引用，获得它所指向的对象

  p->成员变量 等价于 (*p).成员变量

  p.get() 返回p保存的指针，若智能指针释放了其对象，返回的指针所指向的对象也就消失了

  swap(p, q) 交换p、q中的指针，p.swap(q)
```
<hr/>

```
  make_shared<T> (args) 返回一个shared_ptr, 指向一个动态分配类型为T的对象，args初始化此对象的参数

  shared_ptr<T> p(q)   p是shared_ptr q的拷贝： q的引用计数++, q中智能指针的类型必须能转化为T*

  p = q                p、q均为shared_ptr, 所指的类型必须能相互转化，q的引用计数++，p的引用计数--，若p.use_count() = 0; p管理的内存将被释放

  p.unique()           若p.use_count()为1，返回true,否则返回false 
```
### 2. 内部采用引用计数，详见如下图
![](https://img-blog.csdnimg.cn/5f693d90c02c4a9ab4d888be04f83e0f.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2NwcF9sZWFybmVy,size_16,color_FFFFFF,t_70#pic_center)
<hr/>

解释：对于特定内存的shared_ptr内部有一个atomic的计数器，每有一个shared_ptr指向该内存结构则count++ <br/>

### 3.shared_ptr用法实例 <br/>
```
//两个类型的定义 
class Person
{
public:
    Person(int v) {
       this->no = v;
       cout << "构造函数 this->no = " << this->no << endl;
    }
    ~Person() {
       cout << "析构函数 this->no = " << this->no << endl; 
    }
private:
    int no;
};
class Destruct
{
public:
   void operator()(Person *p) {
       cout << "仿函数 删除内存." << endl;
       delete p;
   }
};
```

### 4. shared_ptr的各种方法
**4.1 引用计数的使用---调用use_count函数可以获得当前托管指针的引用计数。**
```
shared_ptr<Person> sp1;
shared_ptr<Person> sp2(new Person(2));

cout << "sp1.use_count() = " << sp1.use_count() << endl;
cout << "sp2.use_count() = " << sp2.use_count() << endl;

sp1 = sp2;                     //赋值构造（两个智能指针绑定）      sp1的引用计数-- sp2的引用计数++

cout << "sp1.use_count() = " << sp1.use_count() << endl;
cout << "sp2.use_count() = " << sp2.use_count() << endl;

shared_ptr<Person> sp3(sp1);   //拷贝构造 (两个智能指针绑定)    sp1的引用计数++

cout << "sp1.use_count() = " << sp1.use_count() << endl;
cout << "sp2.use_count() = " << sp2.use_count() << endl;
cout << "sp3.use_count() = " << sp3.use_count() << endl;
```


输出结果：<br/>
构造函数 this->no = 2<br/>
0<br/>
1<br/>
2<br/>
2<br/>
3<br/>
3<br/>
3<br/>
析构函数 this->no = 2<br/>

**结果分析：**<br/>
1.只会调用1次构造函数和析构函数<br/>
2.对于同一块内存的引用计数取决于 赋值、拷贝了几个变量<br/>
3.使用use_count()函数获取该块类型地址的shared_ptr变量的个数<br/>
<hr/>

```
多个独立的shared_ptr指向同一块内存，会发生内存泄露
int *a = new int(60);

shared_ptr<int> p1(a);
shared_ptr<int> p2(a);

cout << *p1 << endl;
cout << p1.use_count() << endl;

cout << *p2 << endl;
cout << p2.use_count() << endl;

// 会发生内存泄露： 两个独立shared_ptr同时指向同一个内存空间，该内存会被释放两次
```
**4.2 shared_ptr智能指针的构造**
```
1). shared_ptr< T > sp1; 空的shared_ptr，可以指向类型为T的对象

shared_ptr<Person> sp1;
Person *p = new Person(11);
sp1.reset(p);                   //sp1接管p

2). shared_ptr< T > sp2(new T()); 定义shared_ptr,同时指向类型为T的对象

shared_ptr<Person> sp2(new Person(22));
shared_ptr<Person> sp3(sp1);

3).shared_ptr<T[]> sp4; 空的shared_ptr，可以指向类型为T[]的数组对象 C++17后支持

sharde_ptr<Person[]>sp4;

4).shared_ptr<T[]> sp5(new T[] { … }); 指向类型为T的数组对象 C++17后支持

sharde_ptr<Person[]>sp5(new Person[5]{3,4.5,6,7});

5).shared_ptr< T > sp6(NULL, D()); //空的shared_ptr，接受一个D类型的删除器，使用D释放内存

shared_ptr<Person> sp6(NULL, Destruct());

6).shared_ptr< T > sp7(new T(), D()); //定义shared_ptr,指向类型为T的对象，接受一个D类型的删除器，使用D删除器来释放内存

sharde_ptr<Person> sp7(new Person(77), Destruct());
```
**4.3 初始化 及 赋值**
```
4.3.1 初始化的两种方式

(1) 构造函数方式
shared_ptr<int> p1(new int(88));
shared_ptr<int> p2(p1);

(2)使用make_shared 初始化对象，分配内存效率更高(推荐使用) 
make_shared函数的主要功能是在动态内存中分配一个对象并初始化它，返回指向此对象的shared_ptr; 
用法：make_shared<类型>(构造类型对象需要的参数列表);

shared_ptr<int> up3 = make_shared<int>(2);                  // 多个参数以逗号','隔开，最多接受十个
shared_ptr<string> up4 = make_shared<string>("字符串");     
shared_ptr<Person> up5 = make_shared<Person>(9);
shared_ptr<string> up4 = make_shared<string>(10, '9');      // 9999999999

解释：
=左边 up3、up4、up5是存放在栈上 =右边是对象是存放在堆上
```

```
4.3.2 赋值
shared_ptr<int> up = new int(0);                           // XXXXX 错误
shared_ptr<int> up1(new int(10));
shared_ptr<int> up2(new int(20));
up1 = up2;                                                  //up1的计数归0, up2(new int(20))将共享new int(20)给up1,则new int(20)的引用计数为2

错误原因：
  接受指针参数的智能指针构造是explicit的，因此不能将一个内置指针隐式转换为一个智能指针，必须要采用直接初始化的方式进行初始化智能指针；
shared_ptr<int> clone(int p) 
{
    return new int(p);                   // 也是错误的
}
```
**4.4 主动释放对象、重置**
```
4.4.1 主动释放对象
share_ptr<int> up1(new int(10));
up1 = nullptr;                                             //up1 = NULL up1的引用计数-1, 若cnt = 0; 则释放up1所指向的内存
```
```
4.4.2 重置
p.reset() ;                                               //将p重置为空指针，所管理对象引用计数 减1
p.reset(p1);                                              //将p重置为p1（的值）,p 管控的对象计数减1，p接管对p1指针的管控
p.reset(p1,d);                                            //将p重置为p1（的值），p 管控的对象计数减1并使用d作为删除器
p1是一个指针
```
**4.5 交换**
```
p1、p2假设为智能指针,其类型为shared_ptr<T>

std::swap(p1, p2);                                     //交换p1、p2的管理对象, 原对象的引用计数不变
p1.swap(p2);                                           //交换p1、p2的管理对象, 原对象的引用计数不变
```
<hr/>

## 5. 智能指针shared_ptr的使用陷阱
当A中有B的sharde_ptr<B>, B中有A的shared_ptr<A>的时候; shared_ptr作为被管控的对象的成员时，使用不当会因交叉引用造成无法释放资源!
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
    }
private:
    shared_ptr<B> m_b;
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
        this->m_a = a;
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
    //此时spa、spb的引用计数均为2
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
spa.usecount() = 2<br/>
spb.usecount() = 2<br/>

结果分析：<br/>
为什么没有调到A、B的析构原因：
spa、spb的引用计数为2，在useTrap函数调用之后其spa、spb的引用计数为1, 所以未调用A、B的析构函数<br/>

_**结论：所以在使用shared_ptr智能指针时，要注意避免对象交叉使用智能指针的情况！ 否则会导致内存泄露！**_
<hr/>

### 6. 如果是单方获得管理对方的共享指针，那么这样着是可以正常释放掉的
```
void useTrap()
{
   shared_ptr<A> pa(new A());
   shared_ptr<B> pb(new B());
   //pa.setBMemeber(pb);
   pb.setAMember(pa);
}
输出结果: (1)
AAA : construct func
BBB : construct func
BBB : destruct func
AAA : destruct func

//注释下一句 即注释pb.setAMember(pa)  
输出结果：(2)
AAA : construct func
BBB : construct func
AAA : destruct func
BBB : destruct func

//两句都不注释
输出结果: (3)
AAA : construct func
BBB : construct func
```
<hr>

结论分析：<br>
**A中有B的智能指针，B中有A的智能指针，只能有单方获得管理**

### 7. 普通指针和shared_ptr对比
```
void use1(T arg) 
{
    shared_ptr<FOO> p = factory(arg);     // 函数中使用p
}// p离开作用域，指向的内存会被自动释放掉

解释：
    由于p是use1函数的局部变量，在use1函数finish的时候p会被销毁，p被销毁前，检查p的引用计数并检查其是否为0;
   
     此例假定p是唯一引用factory返回对象的内存, p则会被销毁; 若有其它shared_ptr也指向此块内存，它则不会被释放

shared_ptr<FOO> use2(T arg) 
{
    shared_ptr<FOO> p = factory(arg);     // 函数中使用p
    return p;                             // return p使得引用计数进行了递增操作
}// p离开作用域，指向的内存不会被释放掉

void use1(T arg) 
{
    FOO* p = factory(arg);     // 函数中使用p, 但不delete
}// p离开作用域，指向的内存不会被释放掉

```
### 8. shared_ptr作为函数参数传递-----本质 值传递，实参会被拷贝，引用计数自增
```
void test(shared_ptr<int> p)
{
    ++*p;
    count << "值传递，引用计数++" << p.use_count() << endl;
}

int* a = new int(999);
shared_ptr<int> p1(a);

cout << *p1 << endl;
cout << p1.use_count() << endl;

test(p1);
cout << *p1 << endl;
cout << p1.use_count() << endl;
```
### 9. 普通指针内存交给了shared_ptr后就不能用普通指针来访问shared_ptr所指的内存
```
void test(shared_ptr<int> p)
{
    ++*p;
    count << "值传递，引用计数++" << p.use_count() << endl;
}

int *x = new int(1024);
test(x);                    // XXXXX 不能将int* 转化为shared_ptr<int>

test(shared_ptr<int>(x));   // OK
cout << *x << endl;         // XXXXX 此时的x是一个悬空指针，其值未定义
```
### 10. 不能将this指针作为shared_ptr返回
```
// 返回this指针的错误做法
class A
{
public:
    shared_ptr<A> getSelf() {
        return shared_ptr<A>(this);
    }
    ~A() {
        cout << "destructor A" << endl;
    }
};

int main()
{
    shared_ptr<A> sp1(new A);
    shared_ptr<A> sp2 = sp1->getSelf();       // 会执行两遍的析构函数 原因：同一个this指针构造了两个智能指针 sp1、sp2(会导致重复的析构)
    return 0;
}

// 返回this指针的正确做法
class A ：public std::enable_from_this<A>
{
public:
    shared_ptr<A> getSelf() {
        return shared_from_this();
    }
    ~A() {
        cout << "destructor A" << endl;
    }
};

int main()
{
    shared_ptr<A> sp1(new A);
    shared_ptr<A> sp2 = sp1->getSelf();       // 则sp1、sp2都会指向同一个this指针
    return 0;
}
```