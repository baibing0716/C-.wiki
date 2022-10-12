# 一、map (插入顺序与遍历顺序不一致)

##     有序性（默认按key排序），这是map结构最大的优点，其元素的有序性在很多应用中都会简化很多的操作

##     原因： map底层数据结构为红黑树，非严格意义的平衡二叉搜索树，所以map有序

###    缺点：空间占用率高，因为map内部实现了红黑树，虽然提高了运行效率，但是因为每一个节点都需要额外保存父节点、孩子节点和红/黑性质，使得每一个节点都占用大量的空间

适用处：对于那些有顺序要求的问题，用map会更高效一些

# 二、 unordered_map (插入顺序与遍历顺序一致)

## 优点： 因为内部实现了哈希表(但是是无序的)，因此其查找速度非常的快

## 缺点： 哈希表的建立比较耗费时间

## 适用处：对于查找问题，unordered_map会更加高效一些，因此遇到查找问题，常会考虑一下用unordered_map

### 2.1  构造函数及赋值构造函数
```
//2.1.1 默认的构造函数
unordered_map() : unordered_map( size_type(/implementation-defined/) )

unordered_map<int, string> m1;

//2.1.2 列表构造函数，构造拥有范围 [first, last) 的内容的容器。
template< class InputIt > unordered_map( InputIt first, InputIt last,size_type bucket_count,const Hash& hash,const Allocator& alloc ) : unordered_map(first, last, bucket_count, hash, key_equal(), alloc) {}

unordered_map<int, string> m2 = {{1, "This"}, {2, "is"}};

//2.1.3 复制构造函数----深拷贝 **就是a拷贝到b中，需要在b中首先开辟一片空间在将a中的内容复制过去**
unordered_map( const unordered_map& other );

unordered_map<int, string> m3 = m2;

//2.1.4 移动构造函数----浅拷贝 **就是将a中的指针直接复制到b中，同时要将a中的指针指向的位置改变。**
unordered_map( unordered_map&& other );

unordered_map<int, string> m4 = std::move(m3);

//2.1.5 范围构造函数，构造拥有 initializer_list init 内容的容器，同 unordered_map(init.begin(), init.end())
unordered_map( std::initializer_list<value_type> init,size_type bucket_count,const Allocator& alloc ) : unordered_map(init, bucket_count,Hash(), key_equal(), alloc) {}

unordered_map<int, string> m5(m3.begin(), m3.end());
```
### 2.2 浅析拷贝构造函数、移动构造函数
```
class A {
public:
  A (int n) 
  {
      val   = n;
      pdata = new int[n];
      for (int i = 0; i < n; i++) 
      {
          pdata[i] = i;
      }
  }
  A(const A& a1):num(a1.num)       //拷贝构造函数深度复制----重新对类内的指针进行了申请空间
  {
      this->pdata = new int[num];
      for (int i = 0; i < a1.num; i++) {
          this->pdata[i] = a1.pdata[i];
      }
  }
  A(A&& a2):num(a2.num),pdata(a2.pdata) //被当成右值的对象a2,(1)内部指针要被修改，(2)所有权的转移，(3)且指针是直接赋值---即浅拷贝
  {
      a2.pdata = nullptr;
      a2.num   = 0;
  }
private:
  int num;
  int *pdata;
};

int main()
{
    A a1(10);
    A a2(std::move(a1));
}
```
### 2.3 迭代器
```
iterator begin() ;              //返回指向 unordered_map 首元素的迭代器。若 unordered_map 为空，则返回的迭代器将等于 end() 。

const_iterator cbegin() const ; //同上

iterator end() ;               //返回指向 unordered_map 末元素后一元素的迭代器。此元素表现为占位符；试图访问它导致未定义行为。

const_iterator cend() const;  //同上

int main()
{
     unordered_map<int, string> m1 = {{1, "This"}, {2, "is"}, {3, "an"}, {4, "apple"}};
     for (auto it = m1.begin(); it != m1.end(); it++) {
         cout << it->first << " " << it->second << endl;
     }
}
```



