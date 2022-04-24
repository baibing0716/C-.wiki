# 智能指针auto_ptr
### 一、auto_ptr缺点
1.任何时候只能有一个智能指针对象指向那块内存区域,不能有两个对象同时指向那块内存区域.<br/>
2.即使通过**拷贝构造函数** 或 **通过操作符=赋值**后,**原来的那个智能指针对象也会失效**.只有新的智能指针对象可以有效使用.<br/>
3.基于以上两条auto_ptr不能应用于STL容器,因为容器经常存在值拷贝<br/>
示例：
```
auto_ptr<int> ap( new int(44) ); 
然后ap被放进另一个容器后,ap就报废了不能再用了.
```
### 二、智能指针三个常用的函数
(1) get()函数
a. get()---------- 获取智能指针托管的指针地址
```
auto_ptr<TEST> t(new TEST);
TEST *tmp = t.get();
cout << "tmp->getCnt() = " << tmp->getCnt << endl; //不能再用t访问
通常不这样用, 直接用智能指针操作就可以，不需要再赋值给另一个指针变量
```
```
get()函数原型
_NODISCARD _Ty* get() const noexcept
{
   return (m_auto_ptr);
}
```
<hr/>

(2) release()函数
b. release()------ 取消智能指针对动态内存的托管 即 智能指针不再对该指针进行管理，改由管理员进行管理
```
auto_ptr<TEST> t(new TEST);
TEST *tmp = t.release();     //取消智能指针对内存的管理
delete tmp;                  //必须手动释放之前申请的内存
```
```
release()函数原型
_Ty* release() noexcept
{
    _Ty* _Tmp   = m_auto_ptr;
    m_auto_ptr = 0;
    return _Tmp;
}
```
<hr/>

(3) reset()函数
c. reset()------- 重置智能指针托管的内存地址，如果地址不一致，原来的会被析构掉
```
auto_ptr<TEST> t(new TEST);

t.reset();                          \\释放掉智能指针托管的地址，并将其置为NULL

t.reset(new TEST());                \\释放掉智能指针托管的地址，用参数指针取代t
```
```
reset()函数原型
void reset(_Ty* _ptr = nullptr)
{
    if(_ptr != m_auto_ptr)
        delete m_auto_ptr;
    m_auto_ptr = _ptr;
}
```
<hr/>

### 三、实例分析auto_ptr缺点的原因
1.尽可能不要将auto_ptr 变量定义为全局变量或指针;
```
//没有意义 用全局变量也是一样的
auto_ptr<TEST> *t = new auto_ptr<TEST>(new TEST());
```
2.不要把auto_ptr 智能指针赋值给同类型的另外一个 智能指针;
```
auto_ptr<TEST> t1(new TEST);
auto_ptr<TEST> t2(new TEST);
t1 = t2;                      //禁止这样操作
```
3.C++11 后auto_ptr 已经被“抛弃”，已使用unique_ptr替代！<br/>
被抛弃的原因如下：<br/>
a) 复制或者赋值都会改变资源的所有权
```
auto_ptr<string> p1(new string("11111"));
auto_ptr<string> p2(new string("22222"));

cout << "p1 addr =" << p1.get() << endl;
cout << "p2 addr =" << p2.get() << endl;

p1 = p2;

cout << "after operation :p1 = p2 " << endl;
cout << "p1 addr =" << p1.get() << endl;
cout << "p2 addr =" << p2.get() << endl;      //p2的地址为0x0000000
```
b) 在STL容器中使用auto_ptr存在着重大风险，因为容器内的元素必须支持可复制和可赋值
```
vector<auto_ptr<string>> vec;
auto_ptr<string> p3(new string("33333"));
auto_ptr<string> p4(new string("44444"));

//**必须要进行std::move才能插入容器中**
vec.push_back(std::move(p3));
vec.push_back(std::move(p4));

//访问vec元素
cout << "vec.at(0) = " << *vec.at(0) << endl;
cout << "vec[1] = " << *vec[1] << endl;

**//赋值之后**
vec[0] = vec[1];
cout << "vec.at(0) = " << *vec.at(0) << endl;
cout << "vec[1] = " << *vec[1] << endl;          //会报错 因为其托管权转移了vec[0]

```
c) 不支持对象数组的内存管理
```
auto_ptr<int []> arr(new int[6]);  //ERROR 不支持这样的操作
```