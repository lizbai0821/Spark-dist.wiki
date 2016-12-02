# Problems 
* Data in row group is small ( a tools to inspect row group number and the size of each row group)
* HDFS parquet file is small
* dist-2 is ok but how known reason, why no 'collect' for sorting histogramInfo
* Range query and some select query is strange with limit operator ( caching ??)

# ToDo
* Prepare again Spark dist, test all again (ask Kaize to do) 
* Get some example from `/BH_parquet2` and `/BH_parquet` in HDFS
  * get the size of a row group 
  * get the size of metadata
* Get the queries from `/opt/spark_test/tools/src`
* Remove debug message
* Reduce early stop taking element

# Steps for testing spark

# Commands for switching spark
```
/opt/spark/spark-dist/sbin/stop-all.sh
ln -sfn /opt/spark/
```