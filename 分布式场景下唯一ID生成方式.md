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

Linux UUID解析命令：uuidparse 467e8542-ledd-4alf-9383-0b18c9489c93

Linux UUID生成原理： （1）基于当前时间 依赖主机MAC地址和时间 优点：保证唯一性  缺点：暴露MAC地址和生成时间
 
```