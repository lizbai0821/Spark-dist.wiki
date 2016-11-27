# Testing flow 
1. Checkout this repo to `/opt/spark_test`
```
git clone https://github.com/lizbai0821/Spark-dist.git /opt/spark_test
```
2. Check master, slaves ip and host name
3. Check java version (ensure it is 1.8 otherwise install java 8 from `/opt/spark_test/java-dist`)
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
9. Start Hadoop HDFS
```
/opt/spark_test/hadoop-dist/sbin/start-dfs.sh
```
10. Check HDFS status by browse `http://master:50070`
11. Start Apache Spark 
```
/opt/spark_test/spark-dist/sbin/start-all.sh
```
12. Check Apache Spark by browse `http://master:8080`
13. Run sample application
14. Check the spark configuration and data locality through `http://master:4040`
15. Run the benchmark

### Remark
* NameNode heap: 4GB
* DataNode Heap: 1GB