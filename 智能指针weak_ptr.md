# 智能指针weak_ptr
## 1. 智能指针weak_ptr的来源
   为配合 shared_ptr 而引入的一种智能指针来协助 shared_ptr 工作, 它只可以从一个 shared_ptr 或另一个 weak_ptr 对象构造。
## 2. 智能指针的weak_ptr特点
   1) 其weak_ptr的构造和析构不会引起引用计数的增加或减少。
   2) 没有重载*与->操作符，因此不能使用这两个操作符
   3) 可以使用lock()函数来获得一个可用的shared_ptr对象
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

# 智能指针weak_ptr对shared_ptr的改进体现
```

```
 