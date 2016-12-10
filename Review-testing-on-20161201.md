# Problems 
* Data in row group is small ( a tools to inspect row group number and the size of each row group)
* HDFS parquet file is small
* dist-2 is ok but how known reason, why no 'collect' for sorting histogramInfo
* Range query and some select query is strange with limit operator ( caching ??)

# ToDo
* ~~Prepare again Spark dist, test all again (ask Kaize to do) ~~
* ~~Get some example from `/BH_parquet2` and `/BH_parquet` in HDFS~~
  * get the size of a row group 
  * get the size of metadata
* ~~Get the queries from `/opt/spark_test/tools/src`~~
* ~~Remove debug message~~
* Reduce early stop taking element
* ~~Repack spark DataLoad with `repartition()` before `write()`~~
* ~~Pack Mac Pro maven ivy dep~~
# Prepare files to upload 
* New 5 Spark-dist 
* Parquet tools (from parqet-mr)

# Steps for testing spark

# Commands for switching spark
```
/opt/spark/spark-dist/sbin/stop-all.sh
ln -sfn /opt/spark/
```
#Inspection

Parquet File | File Size | # of Row group num | # of tuple of row group | Total size of row group (bytes)(decompress)
--- | --- | --- | --- | ---
Huawei Parquet 1 | 1590779 | 1 | 11448 | 2080199
Huawei Parquet 2 | 985668 | 1 | 4438 | 1014732
Polyu | 1694231 | 1 | 31871 | 2904989

# flow
1. Upload data (me)
2. Load parquet with new benchmark jar 
<http://fafaoc.net/spark/benchmark.tar>
  * without BH
  * with BH
3. Run spark-dist (stock vs 5)
4. Consider remove data cache
4. Lower down parquet block size and run 
```scala
// add to LoadData.scala
val blockSize = 1024 * 1024 * 16      // 16MB
sc.hadoopConfiguration.setInt( "dfs.blocksize", blockSize )
sc.hadoopConfiguration.setInt( "parquet.block.size", blockSize )
```
```
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=0").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=0")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=1").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=1")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=2").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=2")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=3").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=3")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=4").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=4")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=5").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=5")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=6").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=6")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=7").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=7")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=8").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=8")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=9").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=9")
spark.read.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition/last_msisdn=NULL").repartition(6).write.parquet("hdfs:///user/root/test/BH_voice_call_parquet_repartition_16/last_msisdn=NULL")
```


```
#link sparkSQL jar
ln -sfn /opt/spark_test/sparksql/spark-sql_2.11-2.1.0-SNAPSHOT-POLYU-4.jar /opt/spark_test/spark-dist/jars/spark-sql_2.11-2.1.0-SNAPSHOT-POLYU.jar
```
# 20161206 Steps
1. Test Huawei IO 
1. Inspect spark application log to find strangler executor
1. Load Raw Parquet
2. Test base line and our approach again
3. Get row group statistic
4. Revise all query to suitable selectivity 


```bash
for x in 1, 2, 3, 4, 5, 6, 7, 8, 9, 10; do bash -c "/opt/spark_test/spark-dist/bin/spark-submit --class TestCase0 /opt/1205_spark_test/tools/target/scala-2.11/benchmarking_2.11-1.0.jar $(($x + 4)) hdfs:///BH_parquet_16 /root &> out$x &"; done
```

30 concurrent query
```bash
cat /opt/spark_test/spark-dist/conf/slaves | xargs -i -P 3 ssh {} 'for x in 1 2 3 4 5 6 7 8 9 10; do bash -c "/opt/spark_test/spark-dist/bin/spark-submit --class TestCase /opt/spark_test/benchmarking_custom_query.jar $(($x + 4)) hdfs:///BH_parquet_16 /root /opt/spark_test/custom_query &> out$x &"; done'
```