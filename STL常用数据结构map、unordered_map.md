# 一、map (插入顺序与遍历顺序不一致)

##     有序性（默认按key排序），这是map结构最大的优点，其元素的有序性在很多应用中都会简化很多的操作

##     原因： map底层数据结构为红黑树，非严格意义的平衡二叉搜索树，所以map有序

###    缺点：空间占用率高，因为map内部实现了红黑树，虽然提高了运行效率，但是因为每一个节点都需要额外保存父节点、孩子节点和红/黑性质，使得每一个节点都占用大量的空间

适用处：对于那些有顺序要求的问题，用map会更高效一些

### 1.1 map的插入
```
//定义map对象
map<int, string> m;

//map常见插入insert
//(1) pair方式 模板需要指定具体的类型
m.insert(pair<int, string>(0, "student0")); 
// make_pair则不需要指定 make_pair为一个函数
m.insert(std::make_pair(0, "student"));

//(2) value_type方式
m.insert(map<int, string>::value_type(1, "student1"));

//初始化列表插入 void insert(initial_list<value_type> il);
(3) m.insert({{3, "student3"}, {4, "student4"}});

//在指定位置插入，在不同位置插入，效率不同，因为涉及到红黑树的重排
//m.insert(const_iterator position, const value_type& val);
(4) m.insert(m.begin(), pair<int, string>(5, "student5"))

//插入单个键值对，并返回插入位置和成功标志，若插入位置已经存在，则失败
//pair<iterator, bool>insert(const value_type& val)
(5)
  std::pair<std::map<int, string>::iterator, bool> ret;
  ret = m.insert(pair<int, string>(6, "student"));

(6) m[2] = "student2"
```
### 1.2 查找
```
//根据key查询，返回值为该关键字的iterator，否则返回指向end的iterator
iterator find(const key_type& key);

const_iterator find(const key_type& key) const;

//查询关键字为key的元素的个数，非0即1，key的唯一性
size_t count(const key_type& key)const;

map<char, int> m;
map<char, int>::iterator it;
it = m.find('a');
if (it != m.end()) {
   cout << "key is " << "a" << "val = " << it->second << endl;
   m.erase(it);
}
```

### 1.3 map删除
```
//删除迭代器指向的position,指向下一个position
iterator erase(iterator pos);

//删除指定范围内的元素，并指向下一个position
iterator erase(const_iterator first, const_iterator last);

//根据key来删除，返回删除元素的个数，由于map中的key的唯一性，所以返回值只能是0或1
size_t erase(const key_type& key);

//清空map,清空后map的size = 0
void clear()
```

### 1.4 容量查询、比较、交换
```
1.4.1 容量查询
  //查询map是否为空
  bool empty();

  //查询map的键值对的数量
  size_t size();

  //查询库或系统对map最大键值对数量的设定
  size_t max_size();

1.4.2 顺序比较（比较key在map中位置即key的先后顺序）
  
  key_compare key_comp()const;
  
  map<char, int> m;
  map<char, int>::key_compare mycomp = m.key_comp();
  m['a'] = 100;
  m['b'] = 200;
  mycomp('a', 'b');           //a在b前故返回为true 否则为false
1.4.3 两个map的内容互换
  void map(map& other);
```
### 1.5  逻辑比较 > < >= <= ==
```
==的时候必须key == key value == value才成立
其余默认时候以key排序

###1.6 获取map的key、value
```
auto it = map.begin();
cout << "key:" << it->first <<" value:" <<it->second << " ";
注意点：
（1）it->first及it->second后边没有括号
（2）当value为一个结构时，直接输出it->second会报错
error: no match for 'operator<<' (operand types are 'std::basic_ostream<char>' and 'AFCaliData')
         cout << "key:" << it->first <<" value:" <<it->second << " ";
操作符不匹配 “<<” ，操作符的基本数据类型应该为std::basic_ostream<char> 而现在为自定义类型AFCaliData
```
```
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
### 2.4 检查容器的大小及判断容器是否为空
```
bool empty() const ;              //检查容器是否无元素，即是否 begin() == end()
size_type size() const ;          //返回容器中的元素数，即 std::distance(begin(), end())
size_type max_size() const ;      //返回根据系统或库实现限制的容器可保有的元素最大数量，即对于最大容器的 std::distance(begin(), end()) 
```
### 2.5 unordered_map的Ops
```
\\插入
   \\insert的四种插入方式
   (1)std::pair<iterator,bool> insert( const value_type& value );  //插入value

   (2)iterator insert( const_iterator hint, value_type&& value )   //插入 value ，以 hint 为应当开始搜索的位置的非强制建议。

   (3)void insert( InputIt first, InputIt last );                  //插入来自[first, last)范围的元素

   (4)void insert( std::initializer_list<value_type> ilist );      //插入按照初始化列表的方式

   \\emplace插入
   (1)std::pair<iterator,bool> emplace( Args&&… args );            //容器中无拥有该关键的元素，则插入以给定的 args 原位构造的新元素到容器。

   (2)iterator emplace_hint( const_iterator hint, Args&&… args );  //插入新元素到容器，以 hint 为应当放置新元素位置的建议。原位构造元素，即不进行复制或移动操作
  
   (3)pair<iterator, bool> try_emplace(const key_type& k, Args&&… args); //若容器中已存在等价于 k 的关键，则不做任何事

   (4)std::pair<iterator, bool> insert_or_assign(const key_type& k, M&& obj); //若等价于 k 的键已存在于容器中，则赋值 std::forward(obj) 给对应于键 k 的 mapped_type 。若键不存在，则如同用 insert 插入从 value_type(k, std::forward(obj)) 构造的新值

\\删除元素（key、pos、iterator）
  
  \\从容器擦除所有元素。此调用后 size() 返回零
  void clear();
  
  \\移除位置pos的元素
  iterator erase( iterator pos );
  
  \\移除范围 [first; last) 中的元素，它必须是 *this 中的合法范围
  iterator erase( const_iterator first, const_iterator last );
  
  \\移除键等价于 key 的元素（如果存在一个）
  size_type erase( const key_type& key );

  \\移除键比较等价于值 x 的元素（如果存在一个）
  size_type erase( K&& x );

\\交换函数（所有权转移）、合并函数
   void swap( unordered_map& other );         \\将内容与 other 的交换。不在单独的元素上调用任何移动、复制或交换操作

   void merge( std::unordered_map<Key, T, H2, P2, Allocator>& source ); \\试图提取（“接合”） source 中每个元素，并用 *this 的散列函数与键相等谓词插入到 *this 
```
### 2.6 emplace和insert的区别:
```

   emplace不会产生临时变量--原因：emplace是先调用该对象的构造函数生成的对象，再把这个对象插入vector中【使用emplace的前提必须有相应的构造函数】

   insert 产生一个临时变量  插入一个完整的对象到vector容器中

   如何实现其通过emplace插入对象通过构造函数---C++11的特性 std::forward() 及 可变参数模板

struct Demo {
    int a;
    float b;
    explict Demo(int a1):a(a1),b(0.0){}
    Demo(float b1):a(0),b(b1){}
    Demo(int a1, float b1):a(a1),b(b1){}
};

//显示转化 explicit关键字的作用就是防止类构造函数的隐式自动转换 禁止单个参数自动隐私转化为对象如：v.push_back(1);
//如果不加explicit关键字 其v.push_back(1);     OK
int main()
{
    vector<Demo> v;
    Demo d(1, 1.1);
    v.push_back(Demo(1));    
    v.insert(v.begin(), d);
    v.emplace_back(v.end(), 2, 2.2);
    v.emplace_back(3, 3.3);
    v.emplace_back(4.4);                  //但v.emplace_back(5); 错误 (1) explicit关键字  (2)注释掉 explicit那句也不行，没有对应的构造函数，emplace利用构造函数插入对象，所以不会产生临时对象
} 
```
### 2.7 查找定位
```
\\定位
    T& at( const Key& key );             //返回到拥有等于 key 的关键的元素被映射值的引用

    T& operator[]( const Key& key );     //返回到映射到等于 key 的键的值的引用，若这种键不存在则进行插入

    T& operator[]( Key&& key );          //返回到映射到等于 key 的键的值的引用，若这种键不存在则进行插入

\\检查容器中是否有键等价于 key 的元素
    bool contains( const Key& key ) const;    //存在: true   不存在:false

\\查找
    size_type count( const Key& key ) const;  //返回拥有比较等于指定参数 key 的关键的元素个数，因为此容器不允许重复故返回值要么是 1 要么是 0 ;

    size_type count( const K& x ) const;      //返回键比较等价于指定参数 x 的元素数;

    iterator find( const Key& key );          //寻找键等于 key 的元素;

\\返回容器中所有键等于 key 的元素范围 (不常用)
    std::pair<iterator,iterator> equal_range( const Key& key );                      //范围以二个迭代器定义，指向所需范围的首元素

    std::pair<const_iterator,const_iterator> equal_range( const Key& key ) const;    //范围以二个迭代器定义，指向所需范围的尾元素
```
### 2.8 HashMap中桶接口、哈希策略、观察器等后续用到再补充，不常用。