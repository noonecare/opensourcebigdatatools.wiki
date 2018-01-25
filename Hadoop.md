concept:

MapReduce

HDFS: 
    Design Concepts:
        Blocks, Namenodes and DataNodes, HDFS Federation(?), HDFS High-Availability.
    Interface:
        The Command-line interface
        Webhdfs
        FUSE
        JAVA API
        实际读写时，都是先和 namenode 确认把数据读写到哪个 Block, 然后再连接 Block 所在的主机读写。
        Coherency Model(? 是说当前正在写的 block 对于用户不可见（读）吗)
    Data Ingest with Flume and Sqoop （都用过，但是记不清了）
    Parallel Copying with distcp（hadoop distcp）
    Hadoop Archives(知道有这玩意儿，但是几没用过，也记不清楚了)

Hadoop I/O
    Data Integrity（一看就是通过对比数据的摘要, 比如 md5 值，求摘要的算法有很多）
        Data Integrity in HDFS（我在想，也许读hdfs 文件时，直接可以读出文件的 checksum 值，然后对于读到的文件做 checksum , 比较两个 checksum 值，就可以对比读到的数据是否完整，应该找找是否有这样的源码）
        ChecksumFileSystem(? 我怀疑这就是 hadoop 中一个重要的类)
    Compression
        Codecs(CompressionCodec 类用于压缩文件， CompressionCodecFactory 中提供了 Inferring CompressionCodecs 的方法) 
        Native libraries CodecPool(？)
        Compression and Input Splits（最重要的就是有的 compression 是 splittable 的，有的不是，会导致 map reduce 有不同的并行度， gzip 是 unsplittable 的， bz2 是 spllitable 的）
        Using Compression in MapReduce （不需要做很多，只需要在 JobConf 中设置 mapred.compress.map.output 和 mapred.map.output.compression.codec 属性就可以了）

    Serialization
        The Writable Interface（mapreduce 会把中间结果写到硬盘上，所有所有的类都要可序列化，为此就有了 Writable Interface）
        Writable Classes(?)
        Implementing a Custom Writable(?)
        Serialization Frameworks(?)

    Avro(用过，了解不深， )

        





    
        
