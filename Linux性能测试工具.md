# 一、文件IO性能测试---指标IOPS（Input/Output per second）
## 1.1 Linux自带的工具dd
## 1.2 fio工具（必须掌握）
### 1.2.1 fio工具的作用
```
fio工具用来测试磁盘IO、网络IO的IOPS（Input/Output Per Second）

网络IO、磁盘IO性能参数：（1） IOPS  （2）带宽  （3）响应时间   （4）磁盘繁忙程度、队列深度、每秒队列满的次数等

fio支持的13种不同的IO引擎： libaio、liburing、sync、mmap、PosixAIO、splic、network等
```
### 1.2.2 参数说明
![fio参数说明](https://img2020.cnblogs.com/blog/1802021/202105/1802021-20210512134435190-1160272376.png)
### 1.2.3 fio示例
```
顺序读
fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=read --runtime=100 

--name=自定义  --filename=测试盘的目录 -randrepeat=1 --direct=1绕过机器buff测试结果更真实 --iodepth=1 IO队列深度 fio总并发数 = iodepth * numjobs;

--ioengine=测试时使用的IO引擎 --bs=单次IO块文件大小 --size=本次测试文件的大小 --numjobs=测试线程数  --rw=读写方式 --runtime=测试时间为100s

顺序写

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=write --runtime=100 

随机读

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=randread --runtime=100 

随机写

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=randwrite --runtime=100 


随机读写混合

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=randrw --rwmixread=75 --runtime=100 

解释： --rwmixread=75  在混合读写模式下，read占75%   随机性体现在 --rw=randrw
       --rwmixwrite=30 在混合读写模式下，write占30%  随机性体现在 --rw=randrw

顺序读写混合
fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=rw --rwmixread=75 --runtime=100 
```
## 1.3 Linux操作系统之文件系统IO性能测试iozone
# 二、网络性能测试
## 1.1 网络IO性能测试-------环回网络IO性能测试
## 1.2 网络性能带宽、时延、数据包丢失iperf工具（必须掌握）
## 1.3 网络性能带宽、时延、数据包丢失netperf工具
