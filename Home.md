# Testing flow 
1. Checkout this repo to `/opt/spark_test`
  ```
  git clone https://github.com/lizbai0821/Spark-dist.git /opt/spark_test
  ```
2. Check master, slaves ip and host name
3. Check ssh with key ... if not ok `ssh-keygen`
3. Check java version (ensure it is 1.8 otherwise install java 8 from `/opt/spark_test/java-dist`)
4. Ensure init env start @ profile.d 
```
sudo ln -s /opt/spark_test/init.sh /etc/profile.d/
```
4. Change configuration in `/opt/spark_test/hadoop-dist/etc/hadoop/core-site.xml`
  * fs.defaultFS
6. Change configuration in `/opt/spark_test/hadoop-dist/etc/hadoop/slaves`
7. Change configuration in `/opt/spark_test/spark_conf/spark-defaults.conf`
  * spark.driver.memory             
  * spark.executor.memory 
  * spark.executor.cores
8. Rsync all things to slaves
```
cat /opt/spark_test/hadoop-dist/etc/hadoop/slaves | xargs -i -P 3 rsync -avz /opt/spark_test {}:/opt/
```
9. init hadoop 
```
hadoop namenode -format
```
9. Start Hadoop HDFS
```
/opt/spark_test/hadoop-dist/sbin/start-dfs.sh
```
10. Check HDFS status by browse `http://master:50070`
11. Start Apache Spark 
```bash
/opt/spark_test/spark-dist/sbin/start-all.sh
```
12. Check Apache Spark by browse `http://master:8080`
13. Upload the HDFS data
```bash
hadoop fs -put data /raw_data
```
14. Change code in `/opt/spark_test/tools/src/main/scala/bfload.scala`
15. Compile code by `sbt package`
15. Loading to Parquet format
```bash
/opt/spark_test/spark-dist/bin/spark-sumbit --class BFDataLoad /opt/spark_test/tools/target/scala-2.11/benchmarking_2.11-1.0.jar hdfs:///raw_data hdfs:///org_parquet
```
16. Loading to Parquet format BF
```bash
/opt/spark_test/spark-dist/bin/spark-sumbit --class BFDataLoad /opt/spark_test/tools/target/scala-2.11/benchmarking_2.11-1.0.jar hdfs:///raw_data hdfs:///org_parquet bf
```
17. Change code in `/opt/spark_test/tools/src/main/scala/bfload.scala`
```scala
line 18 : val Path: String = "hdfs://dbg11:8020/user/root/test/voice_call_parquet_"+ args(0)
// Alter all query tempalte 
```
14. Run sample application
```bash
/opt/spark_test/spark-dist/bin/spark-sumbit --class TestCase /opt/spark_test/tools/target/scala-2.11/benchmarking_2.11-1.0.jar hdfs:///raw_data hdfs:///org_parquet bf
```
14. Check the spark configuration and data locality through `http://master:4040`
15. Run the benchmark 

### Remark
* NameNode heap: 4GB
* DataNode Heap: 1GB
```
# Backup git repo
git config http.sslVerify false
https://fafaoc.net/git/spark_test.git
https://github.com/lizbai0821/Spark-dist.git
```
