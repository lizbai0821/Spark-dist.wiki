```scala
spark.conf.set("spark.sql.parquet.compression.codec", "uncompressed")

val blockSize = 1024 * 1024 * 16

sc.hadoopConfiguration.setInt( "dfs.blocksize", blockSize )

sc.hadoopConfiguration.setInt( "parquet.block.size", blockSize )

val df = spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_N")

df.createOrReplaceTempView("VOICE_CALL")

spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=1").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=1")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=2").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=2")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=3").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=3")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=4").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=4")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=5").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=5")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=6").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=6")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=7").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=7")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=8").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=8")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=9").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=9")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=0").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=0")
spark.read.parquet("hdfs:///user/root/test/voice_call_parquet_BH_16/last_msisdn=NULL").repartition(6).write.parquet("hdfs:///user/root/test/BH_16_NoComp/last_msisdn=NULL")
```