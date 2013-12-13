dbref 16

```
@create $Operations/Command
@parent $Operations/Command=$Console
@set $Operations/Command = SAFE
@set $Operations/Command = NO_COMMAND
&ALLOC $Operations/Command=$alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),11,secure(%1),secure(%2),secure(%3)))
&CONT_LIST $Operations/Command=$cont* list:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&CON_STAT $Operations/Command=$con* stat*:th if(u(fn_validate),sdb(sta,v(SDB),12))
&DEFUEL $Operations/Command=$defuel * *:th if(u(fn_validate),sdb(do,v(SDB),51,secure(%1),secure(%0)))
&DETAIL $Operations/Command=$det* *:th if(u(fn_validate),sdb(sta,v(SDB),8,secure(%1)))
&LIST_CONT $Operations/Command=$list cont*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&MODES $Operations/Command=command communications engineering helm inactive monitor navigation off operations science security tactical transporter weapons
&NAME $Operations/Command=Operations Console 1
&OP_ALLOC $Operations/Command=$op* alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),11,secure(%2),secure(%3),secure(%4)))
&OP_STAT $Operations/Command=$op* stat*:th if(u(fn_validate),sdb(sta,v(SDB),7))
&POWER $Operations/Command=$power:th if(u(fn_validate),sdb(sta,v(SDB),9))
&REFUEL $Operations/Command=$refuel * with * *:th if(u(fn_validate),sdb(do,v(SDB),50,secure(%0),secure(%2),secure(%1)))
&SEN_REP $Operations/Command=$sen* rep*:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&SET_SEN $Operations/Command=$set sen* *:th if(u(fn_full_validate),u(cmd_sensor_type,secure(%1)))
&SR $Operations/Command=$sr:th if(u(fn_validate),sdb(sta,v(SDB),1,v(SENSOR_TYPE)))
&STAT $Operations/Command=$stat*:th if(u(fn_validate),sdb(sta,v(SDB),7))
&TRAC $Operations/Command=$trac* o*:th if(u(fn_validate),sdb(do,v(SDB),31,match(nline,secure(%1)*)))
&TRAC_FREQ $Operations/Command=$trac* freq*:th if(u(fn_validate),sdb(do,v(SDB),47,secure(%1)))
&TRAC_LOCK $Operations/Command=$trac* lock *:th if(u(fn_validate),sdb(do,v(SDB),48,secure(%1)))
&TRAC_UNLOCK $Operations/Command=$trac* unloc*:th if(u(fn_validate),sdb(do,v(SDB),49))
&TRAN $Operations/Command=$tran* o*:th if(u(fn_validate),sdb(do,v(SDB),17,match(nline,secure(%1)*)))
&TRAN_FREQ $Operations/Command=$tran* freq*:th if(u(fn_validate),sdb(do,v(SDB),46,secure(%1)))
&TRAN_LOCK_D $Operations/Command=$tran* lock/d* *:th if(u(fn_validate),sdb(do,v(SDB),19,ifelse(match(secure(%2),here),-1,secure(%2)),1))
&TRAN_LOCK_S $Operations/Command=$tran* lock/s* *:th if(u(fn_validate),sdb(do,v(SDB),19,ifelse(match(secure(%2),here),-1,secure(%2)),0))
&TRAN_UNLOCK $Operations/Command=$tran* unloc*:th if(u(fn_validate),sdb(do,v(SDB),21))
```