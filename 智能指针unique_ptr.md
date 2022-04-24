# 智能指针unique_ptr
### 1. unique_ptr来源
背景：由于auto_ptr的缺点,需要技术解决auto_ptr所带来的以下三个问题,引出unique_ptr <br/>
a、复制和赋值会改变资源的所有权，不符合人的直觉。<br/>
b、在 STL 容器中使用auto_ptr存在重大风险，因为容器内的元素必需支持可复制（copy constructable）和可赋值（assignable）。<br/>
c、不支持对象数组的操作<br/>
### 2.unique_ptr特点
a、基于排他所有权模式：两个指针不能指向同一个资源<br/>
b、无法进行左值unique_ptr复制构造，也无法进行左值复制赋值操作，但允许临时右值赋值构造和赋值<br/>
c、保存指向某个对象的指针，当它本身离开作用域时会自动释放它指向的对象。<br/>
d、在容器中保存指针是安全的<br/>
3.对于unique_ptr的特性解释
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