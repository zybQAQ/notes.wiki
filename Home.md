# mapreduce原理笔记

### mapreduce三个含义
1. 基于分布式集群的高性能计算平台
2. 一种并行计算与运行软件框架
3. 一个并行程序设计模型与方法

### mapreduce简介
1.mapreduce将运行在集群上复杂的并行计算模型抽象为map和reduce两个模型
2.易于编程，无需关心并行运算的底层通信等细节问题，只关注于自身计算逻辑实现
3.分而治之思想的体现，hdfs上的大规模数据集，可以被分为多个splits，再由多个map任务读取
4.mapreduce框架一般遵循移动数据不如移动计算，减少数据传输的网络成本开销
5.mapreduce使用Master/Slave架构，master节点部署Jobtracker，Slave节点部署多个TaskTRacker，核心是一个master可以多个slave，易于扩展

### mapreduce特点
1.易编程
2.良好的扩展性
3.较高的容错性

### mapreduce体系结构
Client：
* 用户使用client提供的接口提交任务
* 用户可以通过client了解任务的运行状态

JobTracker
* 负责资源监控调度
* 管理tasktracker的运行和状态，发现异常tasktracker，转移任务到其他里面
* 跟踪任务的资源，调度信息，并提交给taskscheduler

TaskTracker
* 通过心跳机制向Jobtracker报告状态，执行jobtracker的命令
* 等量划分所在节点的资源为slot，分为mapslot和reduceslot，分别用来运行map任务和reduce任务

### Mapreduce任务工作流程
![](https://cshihong.github.io/2018/05/11/MapReduce%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B.png)
