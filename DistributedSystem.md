# 分部式系统

## 第一课 介绍

大数量集群特性：
- 大量计算单元
- 容错
- 物理间通信
- 安全问题/隔离

挑战：
- 并行
- 局部故障
- 性能

实验：
- MapReduce
- Raft算法
- 容错的k/V存储系统服务
- 分片式K/V服务

基础服务(Infrastructure):将分布式服务抽象成普通服务一样
- 储存
- 通信
- 计算

性能(performance):
- 可扩展性
- 一定错误发生等情况下系统的可用性
- 同上情况下的可恢复性(复制性数据，或NV储存介质)
- 一致性(强、弱一致性,强一致性需要耗费更多的通信)

### MapReduce

Map(k, v), Reduce(k, v)

### GFS

大型储存文件系统

高性能->用分片
分片分布式故障->导致误差
误差->用副本解决
副本->导致一致性低
一致性->导致低性能


GFS,master的数据储存方式:
- 文件名：Chunck句柄数组，将文件拆分成64m大小储存到副本服务器
- 句柄：chunk服务器列表，版本号，primary,祖约有效期
- 日志储存到磁盘，checkpoint用以恢复数据

写数据：
- 寻找最新副本chunk
- 挑选primary, secondary
- 版本自加
- 更新副本
- 写入数据

client发送数据到primary机器，primary机器转发同样的log信息到backup机器并响应到client端，backup端执行primary一样的动作，但外部虚拟机或NIC拦截调响应client的消息，backup确认收到消息了再发送响应信息给client

### 容错算法：Raft

上层:k/v服务
下层:RAFT操作日志。日志保存在磁盘中，崩溃也能恢复

上下层多个server，client端访问server中的leader，leader将操作发送到副本并收到响应，然后操作并响应client。

RAFT有leader，Paxos没有leader，每个时期leader只能有一个，选举记时器到期就开始选取leader

新的leader选出后，以最新的操作日志为准然后比较其他副本的操作，错误修复，没有增加，逐渐回朔到一致

系统重启后，从日志开始重新执行到最新日志，这样保证一致性，但耗费资源和时间，可以使用快照和日志压缩解决部分问题

三个角色：leader，follower，candidate
- 候选人Candidate向所有follower请求投票
- follwer反馈ok,candidate可向自己投票,超过n/2+1的大多数票,就可以成为leader
- 新leader可向follower发送发出指令,如日志复制
- 之后通过心跳进行日志复制通知
- leader当机崩溃,follower中一个成为candidate发出邀票选举
- follower同意后candidate成为leader

### Zookeeper

线性化一致性

a history is line, if "" total order of ops, matches real time, reads see preceping write in the order

zk优势：
- API一致
- N设备尽可能实现N倍性能

zookeeper可请求只读到副本设备

ZK guarantees:
- 线性写
- FIFO client order,write is specified order

ZK配置文件order：
- [write order] delete(ready)
- [write order] write f1
- [write order] write f2
- [write order] create(ready)
- [ZK order] exist(read, watch=true)
- [ZK order] read f1
- [ZK order] read f2

### CRAQ

通过配置文件配置管理器管理复制设备通信方式：RAFT,Paxos, Zookeeper

串行服务，head接受写，消息一直传导到tail再由tail反馈给client

### Aurora

Multi-master系统，多个master写，每个master后面有6个副本(副本用RAFT或Z等)

### Cache Consistency: Frangipani

挑战：超高速缓存，去中心
- 缓存一致性(cache coherence)
    - No cached data W/D lock ACQ l, read from petal write petal, release l
- 原子状态
    - multi-step OPS; ACQ all locks, all read datas write petal, relase
- 崩溃恢复
    - logs

On Revoke
- write log -> petal, then
- write modifed blocks for lock then
- send release

### 分布式交易

- concurrency control
    - 协调员操作begin-end段命令给所有其他设备，执行成功反馈client，错误则回滚操作
    - 崩溃则通过log恢复一致
    - 协调员和其他服务设备也都是RAFT
- atomic commit

```
通讯过程

C-write->X
C-write->Y
X-ack->C
Y-ack->C

C-commit->X
C-commit->Y
```

### Spanner

变种的Paxos类Raft

```
通讯过程

C-read->X
C-read->Y
X-ack->C
Y-ack->C
C-write x->X
C-write y->Y
X-write->X1-write->X2
Y-write->Y1-write->Y2
X-yes->Y
Y-commit->Y1-commit->Y2
Y-commit->X
X-commit->X1-commit->X2
```

### Optimistic concurrency control

直接控制网卡内存

### spark

函数式mapreduce到所有服务器上运行

排序就像分块排序一样计算服务器和每个服务器通讯排序

计算允许容错，重算即可，储存需要容错。
若单worker错误，计算过程有段输入是从其他计算点算出的作为输入，这种情况每个计算服务器将分发的数据储存到物磁盘，以便重新传输给其他计算点防止重复计算

### Cache Consistency: Memcached

大量前端服务器，大量DB服务器，在前端和DB之间插入memccache服务器

### COPS

### ForkConsistency, Certificate Transparency

### BlockStack


