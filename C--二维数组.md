# 一、二维数组
## 2.1 vector的基本介绍
```
vector<int> v;
v.push_back(1);                                # cout << a[0];         输出a[0] 

衍生的两个问题
（1） 处理小数据ok，处理大数据时，vector重新分配时一般会把容量翻倍，这将导致出现大量冗余空间

（2） 二维数组创建时，出现创造失败的情况         # vector<vector<int>> v2;      v2[0].push_back(1);      cout << v2[0][0]; 这三句话第2句话会失败

解决如上问题：
  v.size() 容器中元素的个数       v.capacity 容器容量（最大存储个数）

  v.resize(Contained::size_type n) 强制将容器改为容纳n个元素，调用resize后，v.size == n; 

                                  （1）n < 当前v.size(), 容器尾部的元素会被销毁

                                  （2）n > 当前v.size(), 新默认构造元素append到vector容器的尾部

                                  （3）n > 当前v.capicity(), 元素加入之前会发生重新分配

 v.reserve(Contained::size_type n) 强制将容器的容量改为至少n
```
## 2.2 二维vector遍历方法
```
-----------------------------------------------迭代器遍历------------------------------------
template <class T>
void traversal_two_dimensional_vector(vector<vector<T>> vec)
{
    // typename用于消除歧义，显示告诉编译器vector<vector<T>>::iterator是类型名，而不是某类的成员
    for (typename vector<vector<T>>::iterator iter = vec.begin(); iter != vec.end(); iter++)     
    {
        vector<T> vec_temp = *iter;
        for (typename vector<T>::iterator it = vec_temp.begin(); it != vec_temp.end(); it++)
        {
            cout << *it << "\t";
        }
        cout << endl;
    }
}
-----------------------------------------------迭代器遍历------------------------------------
---------------------------------------------基于range遍历-----------------------------------
template <class T>
void tarversal_vector_use_rangefor(const vector<vector<T>> vec)
{
    for (auto row : vec)
    {
        // cout << boost::typeindex::type_id_with_cvr<decltype(i)>().pretty_name() << endl;  //输出变量i完整类型名
        for (auto e : row)
        {
            cout << e << "\t";
        }
        cout << endl;
    }
}
---------------------------------------------基于range遍历-----------------------------------
--------------------------------------------普通for循环遍历----------------------------------
template <class T>
void tarversal_vector_use_for(const vector<vector<T>> vec)
{
    if (!vec.empty())
    {
        for (unsigned i = 0; i < vec.size(); i++)
        {
            vector<T> vec_temp = vec[i];
            for (unsigned j = 0; j < vec_temp.size(); j++)
            {
                cout << vec_temp[j] << "\t";
            }
            cout << endl;
        }
    }
}
--------------------------------------------普通for循环遍历----------------------------------
--------------------------------------------for_each循环遍历---------------------------------
template <class T>
void tarversal_vector_use_foreach(const vector<vector<T>> &vec)
{
    // cout << boost::typeindex::type_id_with_cvr<decltype(vec_temp)>().pretty_name() << endl; //输出变量i完整类型名
    std::for_each(vec.begin(), vec.end(), [](vector<T> vec_temp) { 
        std::for_each(vec_temp.begin(), vec_temp.end(), [](auto value)
                      { cout << value << "\t"; });
        cout << endl;
    });
}
--------------------------------------------for_each循环遍历---------------------------------
```