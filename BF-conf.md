```
      .config("spark.sql.parquet.enable.histogram", "true")
      .config("spark.sql.parquet.histogram.col.name", "starttime,formatcallerno,callerno,orgcalledno,calledno,formatcalledno")
      .config("spark.sql.parquet.histogram.bound.min", "1435082000,570000,10570000,0,0,500000")
      .config("spark.sql.parquet.histogram.bound.max", "1435089000,580000,10580000,200,20600000,510000")
      .config("spark.sql.parquet.histogram.buckets.num", "7,10,10,2,10,10") //H
      .config("spark.sql.parquet.enable.bloom.filter","true")
      .config("spark.sql.parquet.bloom.filter.expected.entries","117015,123718,2,61910,65774") //BF2 -> B
      .config("spark.sql.parquet.bloom.filter.col.name","formatcallerno,callerno,orgcalledno,calledno,formatcalledno")
```
