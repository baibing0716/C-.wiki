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
```
```
get()函数原型
_NODISCARD _Ty* get() const noexcept
{
   return (m_auto_ptr);
}
```
<hr/>