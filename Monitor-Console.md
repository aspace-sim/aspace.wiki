dbref 20

```
@create $Monitor
@parent $Monitor=$Console
@set $Monitor = SAFE
@set $Monitor = NO_COMMAND
&BEAM_STAT $Monitor=$beam* stat*:th if(u(fn_validate),sdb(sta,v(SDB),5))
&CONT_LIST $Monitor=$cont* list:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&CON_STAT $Monitor=$con* stat*:th if(u(fn_validate),sdb(sta,v(SDB),12))
&DAM_STAT $Monitor=$dam* stat*:th if(u(fn_validate),sdb(sta,v(SDB),10,0))
&DETAIL $Monitor=$det* *:th if(u(fn_validate),sdb(sta,v(SDB),8,secure(%1)))
&ENG_STAT $Monitor=$eng* stat*:th if(u(fn_validate),sdb(sta,v(SDB),2))
&ETA $Monitor=$eta:th if(u(fn_validate),sdb(do,v(SDB),33,0))
&ETA_AT $Monitor=$eta at *:th if(u(fn_validate),sdb(do,v(SDB),33,secure(%0)))
&HELM_STAT $Monitor=$helm* stat*:th if(u(fn_validate),sdb(sta,v(SDB),3))
&LIST_CONT $Monitor=$list cont*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&MISS_STAT $Monitor=$miss* stat*:th if(u(fn_validate),sdb(sta,v(SDB),6))
&MODES $Monitor=communications monitor off inactive
&NAME $Monitor=Monitor Console 0
&NAV_STAT $Monitor=$nav* stat*:th if(u(fn_validate),sdb(sta,v(SDB),3))
&OP_STAT $Monitor=$op* stat*:th if(u(fn_validate),sdb(sta,v(SDB),7))
&POWER $Monitor=$power:th if(u(fn_validate),sdb(sta,v(SDB),9))
&SCI_STAT $Monitor=$sci* stat*:th if(u(fn_validate),sdb(sta,v(SDB),11))
&SEN_REP $Monitor=$sen* rep*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&SET_SEN $Monitor=$set sen* *:th if(u(fn_full_validate),u(cmd_sensor_type,secure(%1)))
&SR $Monitor=$sr:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&STAT $Monitor=$stat*:th if(u(fn_validate),sdb(sta,v(SDB),12))
&TAC_STAT $Monitor=$tac* stat*:th if(u(fn_validate),sdb(sta,v(SDB),4))
&WEAP_STAT $Monitor=$weap* stat*:th if(u(fn_validate),sdb(sta,v(SDB),4))
```