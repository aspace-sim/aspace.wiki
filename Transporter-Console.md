dbref 22

```
@create $Transporter
@parent $Transporter=$Console
@set $Transporter = SAFE
@set $Transporter = NO_COMMAND
&ALLOC $Transporter=$alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),11,secure(%1),secure(%2),secure(%3)))
&CMD $Transporter=
&CONT_LIST $Transporter=$cont* list:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&CON_STAT $Transporter=$con* stat*:th if(u(fn_validate),sdb(sta,v(SDB),12))
&DETAIL $Transporter=$det* *:th if(u(fn_validate),sdb(sta,v(SDB),8,secure(%1)))
&LIST_CONT $Transporter=$list cont*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&MODES $Transporter=communications inactive monitor off transporter
&POWER $Transporter=$power:th if(u(fn_validate),sdb(sta,v(SDB),9))
&SEN_REP $Transporter=$sen* rep*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&SET_SEN $Transporter=$set sen* *:th if(u(fn_full_validate),u(cmd_sensor_type,secure(%1)))
&STAT $Transporter=$stat*:th if(u(fn_validate),sdb(sta,v(SDB),7))
&TRACT $Transporter=$tract* o*:th switch(u(fn_validate),1,sdb(do,v(SDB),31,match(nline,secure(%1)*)))
&TRAN $Transporter=$tran* o*:th if(u(fn_validate),sdb(do,v(SDB),17,match(nline,secure(%1)*)))
&TRANS $Transporter=$trans* o*:th switch(u(fn_validate),1,sdb(do,v(SDB),17,match(nline,secure(%1)*)))
&TRAN_FREQ $Transporter=$tran* freq*:th if(u(fn_validate),sdb(do,v(SDB),46,secure(%1)))
&TRAN_LOCK_D $Transporter=$tran* lock/d* *:th if(u(fn_validate),sdb(do,v(SDB),19,ifelse(match(secure(%2),here),-1,secure(%2)),1))
&TRAN_LOCK_S $Transporter=$tran* lock/s* *:th if(u(fn_validate),sdb(do,v(SDB),19,ifelse(match(secure(%2),here),-1,secure(%2)),0))
&TRAN_UNLOCK $Transporter=$tran* unloc*:th if(u(fn_validate),sdb(do,v(SDB),21))
```