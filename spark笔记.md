## spark笔记

### spark简介
Apache Spark 是专为大规模数据处理而设计的快速通用的计算引擎 Spark是UC Berkeley AMP lab (加州大学伯克利分校的AMP实验室)所开源的类Hadoop MapReduce的通用并行框架，Spark，拥有Hadoop MapReduce所具有的优点；但不同于MapReduce的是——Job中间输出结果可以保存在内存中，从而不再需要读写HDFS，因此Spark能更好地适用于数据挖掘与机器学习等需要迭代的MapReduce的算法

#### spark特点
1. 通用性：spark提供了统一的解决方案，批处理（spark SQL）,实时流处理（spark streamming）, 机器学习（spark Mlib）,图计算（spark GraphX）
2. 易用性：不同于mr框架仅提供map和reduce两种编程模型，spark提供了 超过80种的transform算子和action算子，能够快速支持更为复杂的业务场景
3. 高效性：不同于mr框架，spark不会将计算结果落盘，在内存中存储中间结果，减少了磁盘的IO开销，并通过对并行计算DAG图的优化，减少了任务间的依赖，降低了延迟等待时间。
4. 兼容性：能够和许多开源工具兼容使用，如yarn，k8s，meso等。支持多种数据源读取：如mysql，hdfs，kafka，HBase等
5. 高容错性：使用RDD进行计算，RDD损坏，可以根据血缘重建。在计算过程中，支持使用checkpoint实现容错。<br> 
        checkpoint两种方式：<br>
                            CheckPoint Data<br>
                            Logging The Updates<br>
        
#### spark适用场景
1.批处理，偏重海量数据的处理能力，处理速度在数十分钟到数小时，取决于数据量，代码质量，以及集群资源量<br>
2.交互式查询，数十秒到分钟之间<br>
3.基于实时流的数据处理,通常在数百毫秒到数秒之间

#### spark核心组件
[![alt text](spark组件-1.png "spark核心组件")](https://img2022.cnblogs.com/blog/1601821/202204/1601821-20220416171540634-1258529325.png)
- spark core （核心库）:包含spark的基本功能，涉及RDD的定义，以及RDD的操作，是spark SQL，spark streamming等组件的基础
- spark SQL：通过提供SQL与spark API交互，每个表都被视作一个RDD,spark SQL的查询操作被转换为spark操作。（**面向接口，解耦合**）
- spark streamming :基于spark core实现的高吞吐，可扩展，高可用，高性能的流式数据处理模型，支持从kafka，flume等读取数据，写入hdfs，db等存储介质中

#### spark 专业术语


#### spark运行模式
1. standlone模式
2. spark on mesos
3. spark on yarn
    - yarn client  
    Driver运行在本地，适合本地调试程序
    - yarn cluster  
        Driver运行在集群（Application Master），适合正式环境部署（remote）
4. spark on K8S （新模式）
