# Query

1. `select * from VOICE_CALL where starttime > 1435081600 AND (FORMATCALLERNO = 2 or CALLERNO = 10548854 or ORGCALLEDNO = 118 or CALLEDNO = 20526730 or FORMATCALLEDNO = 552691) AND starttime < 1435130000  AND last_msisdn = '0' limit 5000 `
  * Query with partition key

2. `select * from VOICE_CALL where starttime > 1435081600 AND (FORMATCALLERNO = 2 or CALLERNO = 10545044 or ORGCALLEDNO = 102 or CALLEDNO = 20526770 or FORMATCALLEDNO = 554444) AND starttime < 1435130000 AND last_msisdn = '0' limit 5000 `
  * Query with partition key

3. `select * from VOICE_CALL where starttime > 1435081600 AND (formatcallerno=2 or callerno=10546502 or calledno=20526720 or ORGCALLEDNO=155 or formatcalledno=553688) AND starttime < 1435133000 limit 5000`
  * Point query

4. `select * from VOICE_CALL where starttime > 1435081600 AND (FORMATCALLERNO = 2 or CALLERNO = 10546482 or ORGCALLEDNO = 115 or CALLEDNO = 20526760 or FORMATCALLEDNO = 553310) AND starttime < 1435133000 limit 5000`
  * Point query

5. `select * from VOICE_CALL where starttime > 1435081600 AND ((FORMATCALLERNO > 0 and FORMATCALLERNO < 100) or (CALLERNO > 10545100 and CALLERNO <10545600) or (ORGCALLEDNO > 150 and ORGCALLEDNO < 200) or (FORMATCALLEDNO > 551200 and FORMATCALLEDNO < 551700)) AND starttime < 1435133000 limit 5000`
  * Range query

6. `select cs_refid,ngn_refid,starttime,millisec,service_type from VOICE_CALL where starttime > 1435081600 AND (FORMATCALLERNO = 2 or CALLERNO = 10548247 or ORGCALLEDNO = 150 or CALLEDNO = 20526750 or FORMATCALLEDNO = 554993) AND starttime < 1435133000 limit 5000`
  * Point query with column projection

Query | Our Spark (second) | Original Spark (second)
--- | --- | --- 
1 | 20 | 29 
2 | 15 | 47 
3 | 18 | 138 
4 | 23 | 138 
5 | 8 | 47 
6 | 18 | 29 
