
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
### 1.3 智能指针所包含的头文件 
     #include<memory>
### 1.4 智能指针介绍
      <p>auto_ptr 是c++ 98定义的智能指针模板，其定义了管理指针的对象，可以将new 获得（直接或间接）的地址赋给这种对象。-----目前已被弃用<p/>
      C++11引入的新的智能指针：unique_ptr、shared_ptr、weak_ptr
### 1.5 智能指针用法及实例
```
用法：auto_ptr<类型> 变量名(new 类型)
实例：
auto_ptr<string> str(new string(“helloworld”));
auto_ptr<vector<int>> av(new vector< int >());
auto_ptr<int> array(new int[10])
```
### 1.6 智能指针实现的本质
将智能指针封装为一个智能指针模板类的成员变量,当模板类实例化调用构造函数，实例化对象生命周期结束之后，就会调用其析构函数，而该析构函数中包含其指针成员变量的销毁