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

        Leader:   (1) 处理分发客户端请求  (2) 负责将自己日志sync到Follower上  (3) 定时发送HeartBeat给Follower

        Follower: (1) 将客户端请求到Follower事务重定向到Leader上 (2) 响应Leader的sync日志请求  (3) 响应Candidate的投票请求

        Candidate：
```