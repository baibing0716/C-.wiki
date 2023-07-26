## 1. listen和accpet之间的发生的事情
## 1.1 listen函数内部
```
listen函数内核发生动作：

1. 将服务端创建的svrsockfd由主动套接字变为被动的套接字

2. 被动接受客户端的连接，此时如果netstat -anop |grep "服务端的Port" 可以看到处于Listening状态

3. 创建两个空队列（1）半连接队列：处于三次握手阶段的fd  （2）全连接队列：已经完成连接的fd
```
## 1.2 listen的backlog
```
```