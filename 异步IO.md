一、 IO分类
```
IO分为两大类： 网络IO、文件IO

1）网络IO模型： 
              同步阻塞（BIO blocking）、

              同步非阻塞（NIO Non-Blocking）、

              IO多路复用（MIO Multiplexing）、

              异步IO（AIO Asynchronous)、

              信号驱动IO（SDIO signal-driven）

2）网络IO的设计模型

               Reactor模式

               Proactor模式

3）网络服务器的编程模型          1 + N + M            （1个监听线程、N个IO线程、M个worker线程）           

4) 文件IO模型：
              缓冲区IO（Buffer）： 通用的read、fread等都是以缓冲区的形式
              
              直接IO（Direct）

              内存映射（Memory-Mapped） mmap

              零拷贝(Zero-Copy) sendfile等
```