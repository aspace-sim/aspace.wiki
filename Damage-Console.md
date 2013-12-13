dbref 18

```
@create $Damage Control
@parent $Damage Control=$Console
@set $Damage Control = SAFE
@set $Damage Control = NO_COMMAND
&CON_STAT $Damage Control=$con* stat*:th if(u(fn_validate),sdb(sta,v(SDB),12))
&DAM_STAT $Damage Control=$dam* stat*:th if(u(fn_validate),sdb(sta,v(SDB),10,0))
&ENG_STAT $Damage Control=$eng* stat*:th if(u(fn_validate),sdb(sta,v(SDB),2))
&EXT_DAM_STAT $Damage Control=$ext* dam* stat* on *:th if(u(fn_validate),sdb(sta,v(SDB),10,1,secure(%3)))
&EXT_REPA $Damage Control=$ext* repa* * on *:th if(u(fn_validate),sdb(do,v(SDB),39,first(secure(%2)),last(secure(%2)),1,secure(%3)))
&MODES $Damage Control=engineering damage off monitor inactive
&NAME $Damage Control=Damage Control Console 1
&POWER $Damage Control=$power:th if(u(fn_validate),sdb(sta,v(SDB),9))
&REPA $Damage Control=$repa* *:th if(u(fn_validate),sdb(do,v(SDB),39,first(secure(%1)),last(secure(%1)),0))
&STAT $Damage Control=$stat*:th if(u(fn_validate),sdb(sta,v(SDB),10,0))
```