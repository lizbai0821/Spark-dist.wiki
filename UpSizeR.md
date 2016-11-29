# Use UpSizeR to generate data
Related link: <http://www.comp.nus.edu.sg/~upsizer/#download>  
Use the following materials:
* Schema file: `telecom_schema`
* Scale factor: 2000 (a positive real number)
* Table files: create a folder named "tables" in HDFS, copy `tables/voicecall.tbl` into it (data sample)
* Number reducers: create a folder naming "numReducer" in HDFS, copy `numReducer/abc` into it 

Run it using
```
hadoop jar UpSizeR_Hadoop.jar sg.edu.nus.UpSizeR schemaFileName scaleFactor numReducer
```
where schemaFileName is the path of the schema file, scaleFactor is the scale factor and numReducer is the number of reducers. E.g.,
```
hadoop jar UpSizeR_Hadoop.jar sg.edu.nus.UpSizeR /home/telecom_schema 2000 3
```