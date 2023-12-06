# 一、二维数组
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