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