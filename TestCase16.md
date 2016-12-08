```
/**
  * Created by bairan on 29/11/2016.
  */
import org.apache.spark.{SparkConf, SparkContext}
import org.apache.spark.sql.SQLContext
import org.slf4j.LoggerFactory
import java.io._
import scala.sys.process._

object TestCase16 {
  def main(args: Array[String]) {

    /**
      * args(0): version number to note
      * args(1): input parquet path
      * args(2): output runtime file path
      *
      */

    val conf = new SparkConf()
    conf.set("spark.sql.parquet.enableVectorizedReader","false")
    conf.setAppName("Test Version_"+args(0)+ "_benchmarks")

    val sc = new SparkContext(conf)
    val spark = new SQLContext(sc)
   
    Thread.sleep(10000)

    val pw = new PrintWriter(new File(args(2) + "/Version_" + args(0)+ "_Results"))
    val Path: String = args(1)
    //read parquet file
    val parquetFileDF = spark.read.parquet(Path)

    //parquetFileDF.printSchema()

    //create temp view
    parquetFileDF.registerTempTable("VOICE_CALL")
    val logger = LoggerFactory.getLogger(getClass)


      var starttime:Long =0L
      var endtime:Long=0L
      var str:String=""
      var str2:String=""
      var result_size:String=""

      if(args(0).toInt>2){
      /**
      * Warm up query
      */
        starttime = System.nanoTime()
        val result = spark.sql("select orgcalledno from VOICE_CALL where starttime > 1435082400 AND " +
        " starttime < 1435082600 limit 1")
        str="******* "+ "Warming up is finished" + "*******" + result.collect().length +"\n"
        endtime= System.nanoTime()
        str2= "++++++> Warming up Run time: " + (endtime-starttime)/1000000000.0+"\n"
        pw.write(str+str2)
}

    /**
      * Below are the Six Benchmarks
    */


  
    starttime = System.nanoTime()
    val result1 = spark.sql("select * from VOICE_CALL where starttime > 1435081600 AND " +
      "(FORMATCALLERNO = 2 or CALLERNO = 10548854 or ORGCALLEDNO = 118 or CALLEDNO = 20526730 or FORMATCALLEDNO = 552691)" +
      " AND starttime < 1435130000  AND last_msisdn = '0' limit 5000")  //5,700
    result_size ="Result size: "+result1.collect().length+"\n"
    endtime = System.nanoTime()
    str="======> "+result_size
    str2="++++++> Query #1 Run time: " + (endtime-starttime)/1000000000.0+"\n"
    pw.write(str+str2)


    starttime = System.nanoTime()
    val result2 = spark.sql("select * from VOICE_CALL where starttime > 1435081600 AND " +
       "(FORMATCALLERNO = 2 or CALLERNO = 10545044 or ORGCALLEDNO = 102 or CALLEDNO = 20526770 or FORMATCALLEDNO = 554444)" +  
      " AND starttime < 1435130000 AND last_msisdn = '0' limit 5000") //5,801
    result_size="Result size: "+result2.collect().length+"\n"
    endtime = System.nanoTime()
    str="======> "+result_size
    str2="++++++> Query #2 Run time: " + (endtime-starttime)/1000000000.0+"\n"
    pw.write(str+str2)

/*
    starttime = System.nanoTime()
    val result3 = spark.sql("select * from VOICE_CALL where starttime > 1435081600 AND " +
      "(formatcallerno=2 or callerno=10546502 or calledno=20526720 or ORGCALLEDNO=155 or formatcalledno=553688)" +
      " AND starttime < 1435133000 limit 5000") //41,292
    result_size="Result size: "+result3.collect().length+"\n"
    endtime = System.nanoTime()
    str="======> "+result_size
    str2="++++++> Query #3 Run time: " + (endtime-starttime)/1000000000.0+"\n"
    pw.write(str+str2)

*/
    starttime = System.nanoTime()
    val result4 = spark.sql("select * from VOICE_CALL where starttime > 1435081600 AND " +
     "(FORMATCALLERNO = 2 or CALLERNO = 2 or callerno=10546502 or ORGCALLEDNO = 115 or CALLEDNO = 0 or calledno=20526720 or FORMATCALLEDNO = 553310)" +
      " AND starttime < 1435133000 limit 5000")  //41,355
    result_size="Result size: "+result4.collect().length+"\n"
    endtime = System.nanoTime()
    str="======> "+result_size
    str2="++++++> Query #4 Run time: " + (endtime-starttime)/1000000000.0+"\n"
    pw.write(str+str2)

/*
    starttime = System.nanoTime()
    val result5 = spark.sql("select * from VOICE_CALL where starttime > 1435081600 AND " +
    "((FORMATCALLERNO > 0 and FORMATCALLERNO < 100) or (CALLERNO > 10545100 and CALLERNO <10545600) or (ORGCALLEDNO > 150 and ORGCALLEDNO < 200) or (FORMATCALLEDNO > 551200 and FORMATCALLEDNO < 551700))" +      
      " AND starttime < 1435133000 limit 5000") //8,086,564
    result_size="Result size: "+result5.collect().length+"\n"
    endtime = System.nanoTime()
    str="======> "+result_size
    str2="++++++> Query #5 Run time: " + (endtime-starttime)/1000000000.0+"\n"
    pw.write(str+str2)

    starttime = System.nanoTime()
    val result6 = spark.sql("select cs_refid,ngn_refid,starttime,millisec,service_type from VOICE_CALL where starttime > 1435081600 AND" +
       "(FORMATCALLERNO = 2 or CALLERNO = 10548247 or ORGCALLEDNO = 150 or CALLEDNO = 20526750 or FORMATCALLEDNO = 554993)" +
      " AND starttime < 1435133000 limit 5000")  //38,921
    result_size="Result size: "+result6.collect().length+"\n"
    endtime = System.nanoTime()
    str="======> "+result_size
    str2="++++++> Query #6 Run time: " + (endtime-starttime)/1000000000.0+"\n"
    pw.write(str+str2)
*/   

    pw.close()

    logger.info("suicide")
    spark.sparkContext.stop()

  }
}



```