# 一、LRU算法

### 1.1 LRU算法的核心思想：（Least Recently Used）根据每个节点的最后一次访问时间来对每个结点进行排序。最近一次使用的排在队头，依次类推。【淘汰策略：最近最少使用】

### 1.2 LRU的应用场景：缓冲页的淘汰策略
```
需求分析：

1). 将最近的页链接起来，采用链表的形式。由于新节点插入、旧节点的删除所以采用双向链表的形式

2). 想要快速的访问节点或者快速访问如果已存在节点的访问，所以采用HashMap的形式

3). 快速的插入、删除、添加页面

功能分析：

1). 缓存容量capacity为正整数，缓存的key、value均为int类型

2). 读缓存func get(key int) int：
        
        key存在，返回对应的value

        key不存在，返回-1

3). 写缓冲func put(key int, value int):
         
        key已存在，修改对应value

        key不存在，写入该组缓存，若写入前缓存容量已达上限，则应淘汰最久未使用的缓存（强调：读、写缓存均视为使用）

```
![LRU数据存储方式](https://img-blog.csdnimg.cn/8a419aaaa3694724a3a49a9986ab8abe.png)

### 1.3 双向链表和HashMap的作用

```
1. 使用双向链表 维护 缓冲页面上一次的使用时间：
   
       约定：双向链表的---->（正向）节点按照时间顺序排序，最近使用的最前，越久没使用越靠近链表尾部

       维护：每使用一次缓冲，就将该缓冲对应的链表节点移动到链表的头部，缓冲淘汰时只要删除尾部的节点即可

2. 增加一个HashMap，记录key到链表节点的映射关系; 如果只使用双向链表，每次判断key是否存在时，都要遍历链表.【链表的遍历：从前到后】
```
### 1.4 伪代码
```
读缓存
    key存在：
         在原链表中删除该缓存节点，重新插入到链表头部, 返回对应的value
    key不存在:
         返回-1
Key不存在:
    容量已达上限：
          在链表中删除尾部节点（记录该节点的key）
          根据上一步中记录的key，删除对应的映射关系
          根据输入参数构造新的节点：
          将新的节点插入链表头部
          新增key到新的节点的映射关系
    容量未达上限：
          根据输入参数构造新的节点：
          将新的节点插入链表头部
          新增key到新的节点的映射关系
```
### 1.5 LRU code实现
```
//使用双向链表 + 哈希表 实现
typedef struct Node{
    int m_key;
    int m_value;
    struct Node* pre;
    struct Node* next;
    struct Node(int key, int val) : m_key(key), m_value(val), pre(nullptr), next(nullptr){}
}Node;

class LRUCache
{
public:
    //构造函数
    LRUCache(int size, int capacity) : m_size(size), m_capacity(capacity) 
    {
        head = New Node();
        tail = New Node();
        head->next = tail;       
        tail->pre = head;
    }
    //删除当前节点
    Node* deleteCurrentNode(Node* cur)
    {
        cur->next->pre = cur->pre;
        cur->pre->next = cur->next; 
        return cur;
    }
    //移动节点到最前面，在head和head->next节点之间插入节点
    void moveToHead(Node* cur)
    {
        Node* back = head->next;
        head->next = cur;
        cur->pre   = head;
        back->pre  = cur;
        cur->next  = back;
    }
    //是否为当前最近使用的节点
    void makeRecently(Node* cur)
    {
        Node* tmp = deleteCurrentNode(cur);
        moveToHead(tmp);
    }
    //读缓冲根据key
    int getCache(int key)
    {
        //k存在
        int ret = -1;
        if (hashmap.find(key) != hashmap.end()) {
            Node* tmp = map[key];
            makeRecently(tmp);
            ret = tmp->m_value;
        }
        return ret;
    }
    //写缓冲
    void putCache(int key, int val)
    {
        auto it = hashmap.find(key);
        if (it != hashmap.end()) {
            //创建新节点
            Node* tmp = new Node(key, val);
            hashmap[key] = tmp;
            //把新缓冲页添加到双向链表头
            moveToHead(tmp);
            //判断是否溢出
            m_size++;
            if (m_size > m_capacity) {
                hashmap.erase(tail->prev->m_key);
                deleteCurrentNode(tail->prev);
                --m_size;
            }
        } else {
            //更改节点的值
            Node* tmp = it->second;
            tmp ->m_value = val;
            makeRecently(tmp);
        }
    }
private:
    int m_size;
    int m_capacity;
    unordered_map<int, Node*> hashmap;
    Node* head;
    Node* tail;
};
```