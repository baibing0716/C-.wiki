# 智能指针unique_ptr
### 1. unique_ptr来源
背景：由于auto_ptr的缺点,需要技术解决auto_ptr所带来的以下三个问题,引出unique_ptr <br/>
a、复制和赋值会改变资源的所有权，不符合人的直觉。<br/>
b、在 STL 容器中使用auto_ptr存在重大风险，因为容器内的元素必需支持可复制（copy constructable）和可赋值（assignable）。<br/>
c、不支持对象数组的操作<br/>
### 2.unique_ptr特点
a、基于排他所有权模式：两个指针不能指向同一个资源
b、无法进行左值unique_ptr复制构造，也无法进行左值复制赋值操作，但允许临时右值赋值构造和赋值
c、保存指向某个对象的指针，当它本身离开作用域时会自动释放它指向的对象。
d、在容器中保存指针是安全的