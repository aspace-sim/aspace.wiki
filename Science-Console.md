dbref 19

```
@create $Science
@parent $Science=$Console
@set $Science = SAFE
@set $Science = NO_COMMAND
&ALLOC $Science=$alloc* * *:th if(u(fn_validate),sdb(do,v(SDB),10,secure(%1),secure(%2)))
&BOR_REP $Science=$bor* rep*:th if(u(fn_validate),sdb(sta,v(SDB),15))
&CONT_LIST $Science=$cont* list:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&CON_STAT $Science=$con* stat*:th if(u(fn_validate),sdb(sta,v(SDB),12))
&DETAIL $Science=$det* *:th if(u(fn_validate),sdb(sta,v(SDB),8,secure(%1)))
&ECCM $Science=$eccm:th if(u(fn_validate),sdb(do,v(SDB),10,0,1))
&ECM $Science=$ecm:th if(u(fn_validate),sdb(do,v(SDB),10,1,0))
&ETA $Science=$eta:th if(u(fn_validate),sdb(do,v(SDB),33,0))
&ETA_AT $Science=$eta at *:th if(u(fn_validate),sdb(do,v(SDB),33,secure(%0)))
&EW $Science=$ew *:th if(u(fn_validate),sdb(do,v(SDB),30,match(online,secure(%0)*)))
&LIST_CONT $Science=$list cont*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&LRS $Science=$lrs *:th if(u(fn_validate),sdb(do,v(SDB),26,match(online,secure(%0)*)))
&MODES $Science=inactive monitor off science
&NAME $Science=Science Console 1
&NEB_REP $Science=$neb* rep*:th if(u(fn_validate),sdb(sta,v(SDB),14))
&PLA_NEA $Science=$pla* nea*:th if(u(fn_validate),sdb(sta,v(SDB),17))
&PLA_REP $Science=$pla* rep* *:th if(u(fn_validate),sdb(sta,v(SDB),16,secure(%2)*))
&POWER $Science=$power:th if(u(fn_validate),sdb(sta,v(SDB),9))
&RES_COORD $Science=$res* coord*:th if(u(fn_validate),sdb(do,v(SDB),38))
&SCAN $Science=$scan/* *:th if(u(fn_validate),sdb(sta,v(SDB),13,secure(%1),secure(%0)))
&SCI_ALLOC $Science=$sci* alloc* * *:th if(u(fn_validate),sdb(do,v(SDB),10,secure(%2),secure(%3)))
&SCI_STAT $Science=$sci* stat*:th if(u(fn_validate),sdb(sta,v(SDB),11))
&SEN_REP $Science=$sen* rep*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&SET_COORD $Science=$set coord* * * *:th if(u(fn_validate),sdb(do,v(SDB),37,secure(%1),secure(%2),secure(%3)))
&SET_SEN $Science=$set sen* *:th if(u(fn_full_validate),u(cmd_sensor_type,secure(%1)))
&SR $Science=$sr:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&SRS $Science=$srs *:th if(u(fn_validate),sdb(do,v(SDB),29,match(online,secure(%0)*)))
&STAT $Science=$stat*:th if(u(fn_validate),sdb(sta,v(SDB),11))
```