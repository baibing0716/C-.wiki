# 一、唯一ID的作用
## 1.1 为什么需要唯一ID
```
(1) 全局唯一                        标识唯一对象（存储）

(2) [趋势]排序                      对区间、范围（访问）排序后结果会更高效
```
## 1.2 分布式场景下唯一ID生成方法
```
a. Mysql数据库的auto_increment

b. Redis数据库的INCR或INCRBY

c. Snowflake算法

d. UUID算法
```

## 1.3 UUID（Universally Unique Identitifier 通用唯一标识码）
```
UUID标准格式： 467e8542-ledd-4alf-9383-0b18c9489c93

Linux UUID生成命令：uuidgen 

Linux UUID解析命令：uuidparse 467e8542-ledd-4alf-9383-0b18c9489c93              （32位）

Linux UUID生成原理： （1）基于当前时间 依赖主机MAC地址和时间                       优点：保证唯一性  缺点：暴露MAC地址和生成时间

                    （2）分布式安全UUID 基于时间UUID算法时间戳前4位替换为UID或GID  优点：保证唯一性  缺点：很少使用，常用库未实现

                    （3）基于随机数或伪随机数生成                                优点：实现简单    缺点：重复率高

                    （4）基于MD5算法UUID                                        优点：不同namespace下的UUID唯一 缺点：碰撞问题，只能用于向后兼容

                    （5）基于SHA1算法UUID                                       优点：不同namespace下的UUID唯一 缺点：SHA1运算耗时

UUID总结： 性能高，无网络消耗; 
```
## 1.4 Mysql的自增ID作为UUID
```
Mysql自增ID作为ID原理： 约束 auto_increment即可

Mysql数据库自增ID缺陷优化方案： （1）数据库水平拆分： 设置不同start(初始值)和相同的step(步长), 有效生成了集群中唯一ID，避免了集群中ID生成的操作给DB带来的负载


                              （2）批量生成一批ID：数据库压了减小到先前的 1 / N, 且数据库故障后仍可以使用一段时间（数据库的号段模式）

Mysql的自增ID作为UUID总结： 使用简单且天然有序，但强依赖DBMS且因为部署问题导致单点故障、数据一致性问题
```
## 1.5 Redis的自增ID作为UUID
```
Redis自增ID作为ID原理: 原子操作INCR和INCRBY

Redis自增ID作为UUID总结：不依赖DBMS，使用灵活，性能也比Mysql的auto_increment更高，缺点引入Redis组件，出现单点故障问题，影响序号服务的可用性
```
## 1.6 Snowflake雪花算法
```
Snowflake标准格式：0 - 00000000 00000000 00000000 00000000 0 - 00000000 00 - 00000000 0000                   (64位)

                 1bit符号位      41bit时间戳(ms)               10bit机器ID最多1024 12bit序列号 4096/ms     

Snowflake算法优点：根据业务调整（度量： 数据中心个数、每个数据中心的主机数、1ms内并发数等）bit数，不依赖第三方系统，单机上UUID是单调递增

                  缺点：分布式场景下强依赖机器时钟，若存在时钟回拨则有可能会产生UUID重复或服务不可用； 分布式场景下UUID可能非单调递增

Snowflake由于时钟回拨产生UUID重复或服务不可用解决方案：

                （1）将UUID生成交给特定少量服务器，然后关闭这些Server的时钟回拨能力

                （2）若遇到时钟回拨，则直接报Error，由业务层处理

                （3）对时钟回拨添加超时机制，在超时时间内生成则直接返回；如果超时时间内还未生成UUID，可以将UUID位设计时少量位作为时钟回拨为，每次回拨+1，可得到不同UUID，如果多次产生回拨，直接报Error

Snowflake C++实现方案： https://blog.csdn.net/qq_44918090/article/details/133356010
```
## 1.7 DB的号段模式生成唯一UUID(美团、百度、微信等采用此种方式)
```
号段模式： 先从DB批量获取ID，然后将获取ID缓冲到本地，提供业务获取ID的效率； （一次性取多条缓冲到本地）

          比如查询(1, 1000]这个范围业务，业务只需从本地返回不需要每次请求DB，当获取1001时再从DB重新获取

号段模式底层实现： snowflake算法

```
# 二、Raft算法----分布式环境下
## 2.1 Raft算法是什么？解决哪些问题？
```
Raft算法是： 分布式系统中多个Node数据最终一致性的算法（分布式系统基石）

Raft算法解决问题： 分布式系统中多个Node之间数据的一致性问题
```
## 2.2 Raft算法核心基础
```
(1) Raft算法中角色定义 Leader(领导者)、Follower(追随者)       逻辑角色 Candidate（候选者）; 实际分布式环境只存在Leader、Follower

        Leader（主动请求）:   (a) 处理分发客户端请求  (b) 负责将自己日志sync到Follower上  (c) 定时发送HeartBeat给Follower

        Follower（被动响应）: (a) 将客户端请求到Follower事件重定向到Leader上 (b) 响应Leader的sync日志请求  (c) 响应Candidate的投票请求

        Candidate： 逻辑角色负责选举投票  触发时机：当集群刚启动或Leader宕机时  投票选举：当满足触发时机时，Follower会转化为Candidate，当某个Candidate获得半数以上投票后Candidate会转化为Leader;

(2) Raft算法中时间轴------>任期Term
 
    Raft算法将时间段划分成任意不同长度的任期(term)，任期用连续的number表示，每个任期都会进行一次选举(Election), 如果有Candidate转化为Leader则由该Leader管理集群，

如果票选都被瓜分，仍未选举出Leader，则立即开始下一轮选举动作，直至选举出Leader；Raft算法在一个Term内最多只能有一个Leader

(3) Raft算法中各个节点通信机制------>RPC
 
   保证各个Node数据最终一致性需要两种类型的RPC， 加强各个Follower与Leader之间通信效率还需一种类型RPC

   （a）RequestVote RPC:      Candidate在Election期间发起的Request事件

   （b）AppendEntries RPC:    Leader发起心跳机制，保证Leader和Follower通信且可以进行sync Leader的日志到Follower上

   （c）InstallSnapShot RPC:  针对某些Follower的复制太过落后Leader当前日志，则需要Leader传输SnapShot方式给这些复制日志太过落后的Follower

（4）Raft实现数据一致性关键点：

    Election： 当Leader宕机或者集群新建的时候，会触发Election并得到一个新的Leader
 
    Leader与Follower日志复制： Leader接收到来自客户端请求时，会以日志方式复制到集群中其它Node中，并强制要求其它节点的日志与自己的保持一致

    Safety: 对每一条日志条目【Entry】都有确定的索引【Index】，其它Node不能在该Index对应的位置应用不同的指令

（5）Raft五个特性

    Election Safety【选举安全特性】：          对于一个给定的任期号(term)，至多有一个Leader被选举出来

    Leader Append-Only【Leader只增加原则】:   Leader只会增加日志信息，绝不会删除或覆盖自己的日志

    Log Matching【日志匹配原则】：            如果两个日志都有一个索引Index和任期Term都相同的日志条目(Entry),那么就认为日志从开始到这个索引位置之间全部日志都是相同

    Leader Completeness【领导人完全特性】:   若某个Entry在某个Term中已经提交给该任期的Leader， 那么该日志Entry必然出现在更大Term号的所有领导者中

    State Machine Saftey【状态机安全特性】： 若某个Node把一个已经给定Index的Entry应用到状态机中，那么其他Node在状态机应用该Entry时都不能再用这个Index
```
## 2.3 选举
```
选举时机：集群刚启动或Leader宕机，此时所有的节点都是Follower，初始Term为0，同时启动选举的定时器，每个节点的选举定时器超时时间都在100~500ms之间并不一致（避免同时发起选举）

Follower主动发起选举步骤： （1）增加自己Node的current Term，并切换到Candidate  （2）投自己一票并发送给其他Follower Request RPC请求   （3）等待其它节点Reply

是否给其投票策略: 在任意一个Term内，单个Node只能投一票，Candidate所知道的信息不能比Current Node自己少，遵循先来先得到投票

针对某个Follower的收到其它Node的选举请求： 1. 当收到majority的投票且含自己一票的话，表明自己当选成为Leader   

                                        2. 被告知别的Follower当选，自行切换到Follower 

                                        3. 一段时间内未收到majority投票，则会保持Candidate状态，重新触发选举

对Follower收到其它Node选举请求做出应对策略： 1. 当前Follower赢得选举成为Leader，此时Leader会将消息广播，避免其余节点触发新的选举

                                          2. 在收到Leader发送的心跳消息后，发现Leader的term不低于自己的term，知道有已经有Leader了，于是转换成follower

                                          3. 为了避免平票局面，raft算法引入Randomized Election Timeouts避免平票； 平票引发问题：还会重新选举，降低系统利用率

(1) Follower主动发起选举并赢得选举后，新的leader会立刻给所有节点发消息，广而告之，避免其余节点触发新的选举事件

(2) 是否给其投票策略，若收到Leader发送的心跳消息，发现Leader的term不低于自己的term，知道有已经有Leader了，于是转换成Follower

(3) 出现平票局面，就会在超时后重新举行选举，这种情况降低了系统利用率，为了避免出现这种情况，raft引入了randomized election timeouts来避免平票的情况
```
## 2.4 日志复制
```
```
## 2.5 安全性
```
```