1. Below are the six single-run queries:
```
select * from VOICE_CALL where starttime > 1435081600 AND (FORMATCALLERNO = 2 or CALLERNO = 10548854 or ORGCALLEDNO = 118 or CALLEDNO = 20526730 or FORMATCALLEDNO = 552691) AND starttime < 1435130000  AND last_msisdn = '0' limit 5000")  //5,700
    
select * from VOICE_CALL where starttime > 1435081600 AND FORMATCALLERNO = 2 or CALLERNO = 10545044 or ORGCALLEDNO = 102 or CALLEDNO = 20526770 or FORMATCALLEDNO = 554444 AND starttime < 1435130000 AND last_msisdn = '0' limit 5000") //5,801
   
select * from VOICE_CALL where starttime > 1435081600 AND formatcallerno=2 or callerno=10546502 or calledno=20526720 or ORGCALLEDNO=155 or formatcalledno=553688 AND starttime < 1435133000 limit 5000") //41,292
 
select * from VOICE_CALL where starttime > 1435081600 AND FORMATCALLERNO = 2 or callerno=10546502 or ORGCALLEDNO = 115 or calledno=20526720 or FORMATCALLEDNO = 553310 AND starttime < 1435133000 limit 5000")  //41,355
  
select * from VOICE_CALL where starttime > 1435081600 AND ((FORMATCALLERNO > 0 and FORMATCALLERNO < 100) or (CALLERNO > 10545100 and CALLERNO <10545600) or (ORGCALLEDNO > 150 and ORGCALLEDNO < 200) or (FORMATCALLEDNO > 551200 and FORMATCALLEDNO < 551700)) AND starttime < 1435133000 limit 5000") //8,086,564
    
select cs_refid,ngn_refid,starttime,millisec,service_type from VOICE_CALL where starttime > 1435081600 AND FORMATCALLERNO = 2 or CALLERNO = 10548247 or ORGCALLEDNO = 150 or CALLEDNO = 20526750 or FORMATCALLEDNO = 554993 AND starttime < 1435133000 limit 5000
```


2. Below are the 4 queries for concurrent running
```
select cs_refid,ngn_refid,starttime,millisec,service_type from VOICE_CALL where starttime > 1435081600 AND ((FORMATCALLERNO > 0 and FORMATCALLERNO < 100) or (CALLERNO > 10545100 and CALLERNO <10545600) or ORGCALLEDNO=114 or FORMATCALLEDNO=553554) AND starttime < 1435133000 limit 5000

select cs_refid,ngn_refid,starttime,millisec,service_type,reserved1,reserved2,reserved3,reserved4,reserved5 from VOICE_CALL where starttime > 1435081600 AND ((FORMATCALLERNO > 100 and FORMATCALLERNO < 200) or CALLEDNO=20526730 or ORGCALLEDNO=111 or (FORMATCALLEDNO > 551200 and FORMATCALLEDNO < 551700)) AND starttime < 1435133000 limit 5000

select cs_refid,ngn_refid,starttime,millisec,service_type from VOICE_CALL where starttime > 1435081600 AND ((FORMATCALLERNO > 0 and FORMATCALLERNO < 100) or (CALLERNO > 10545100 and CALLERNO <10545600) or (ORGCALLEDNO > 150 and ORGCALLEDNO < 200) or (FORMATCALLEDNO > 554200 and FORMATCALLEDNO < 554700)) AND starttime < 1435133000 limit 5000

select cs_refid,ngn_refid,starttime,millisec,service_type,reserved1,reserved2,reserved3,reserved4,reserved5 from VOICE_CALL where starttime > 1435081600 AND ((FORMATCALLERNO > 0 and FORMATCALLERNO < 100) or (CALLERNO > 10547100 and CALLERNO <10547600) or (ORGCALLEDNO > 150 and ORGCALLEDNO < 200) or (FORMATCALLEDNO > 553600 and FORMATCALLEDNO < 554200)) AND starttime < 1435133000 limit 5000
```
Q11
```
select cs_refid,ngn_refid,starttime,millisec,service_type,reserved1,reserved2,reserved3,reserved4,reserved5 from VOICE_CALL where starttime > 1435081600 AND (FORMATCALLERNO = 2 or callerno=10546502 or ORGCALLEDNO = 115 or calledno=20526720 or FORMATCALLEDNO = 553310) AND starttime < 1435133000 limit 5000
```