dbref 25

```
@create $Engineering
@parent $Engineering=$Console
@set $Engineering = SAFE
@set $Engineering = NO_COMMAND
&ACT_SYS $Engineering=$act* sys*:th if(u(fn_validate),sdb(do,v(SDB),12))
&ALLOC $Engineering=$alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),27,secure(%1),secure(%2),secure(%3)))
&AUX $Engineering=$aux* *:th if(u(fn_validate),sdb(do,v(SDB),2,fdiv(secure(%1),100)))
&BATT $Engineering=$batt* *:th if(u(fn_validate),sdb(do,v(SDB),3,fdiv(secure(%1),100)))
&BEAM_FREQ $Engineering=$beam freq*:th if(u(fn_validate),sdb(do,v(SDB),44,secure(%0)))
&CLOA_FREQ $Engineering=$cloa* freq*:th if(u(fn_validate),sdb(do,v(SDB),43,secure(%1)))
&CON_STAT $Engineering=$con* stat*:th if(u(fn_validate),sdb(sta,v(SDB),12))
&DEACT_SYS $Engineering=$deact* sys*:th if(u(fn_validate),sdb(do,v(SDB),13))
&DEFUEL $Engineering=$defuel * *:th if(u(fn_validate),sdb(do,v(SDB),51,secure(%1),secure(%0)))
&ENG_ALLOC $Engineering=$eng* alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),27,secure(%2),secure(%3),secure(%4)))
&ENG_STAT $Engineering=$eng* stat*:th if(u(fn_validate),sdb(sta,v(SDB),2))
&FUSION $Engineering=$fus* *:th if(u(fn_validate),sdb(do,v(SDB),2,fdiv(secure(%1),100)))
&HELM_ALLOC $Engineering=$helm alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),7,secure(%1),secure(%2),secure(%3)))
&IMPULSE $Engineering=$imp* *:th if(u(fn_validate),sdb(do,v(SDB),5,switch(secure(%1),max*,sdb(g,v(SDB),eng,imp,max),-max*,neg(sdb(g,v(SDB),eng,imp,max)),cru*,sub(sdb(g,v(SDB),eng,imp,cru),0.000001),-cru*,neg(sub(sdb(g,v(SDB),eng,imp,cru),0.000001)),fdiv(secure(%1),100))))
&M/A $Engineering=$m/a *:th if(u(fn_validate),sdb(do,v(SDB),1,fdiv(secure(%0),100)))
&MAIN $Engineering=$main* *:th if(u(fn_validate),sdb(do,v(SDB),1,fdiv(secure(%1),100)))
&MISS_FREQ $Engineering=$miss* freq*:th if(u(fn_validate),sdb(do,v(SDB),45,secure(%1)))
&MODES $Engineering=engineering damage off monitor inactive
&NAME $Engineering=Engineering Console 1
&NAV_ALLOC $Engineering=$nav* alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),7,secure(%2),secure(%3),secure(%4)))
&OP_ALLOC $Engineering=$op* alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),11,secure(%2),secure(%3),secure(%4)))
&POWER $Engineering=$power:th if(u(fn_validate),sdb(sta,v(SDB),9))
&REFUEL $Engineering=$refuel * with * *:th if(u(fn_validate),sdb(do,v(SDB),50,secure(%0),secure(%2),secure(%1)))
&SCI_ALLOC $Engineering=$sci* alloc* * *:th if(u(fn_validate),sdb(do,v(SDB),10,secure(%2),secure(%3)))
&SEN_ALLOC $Engineering=$sen* alloc* * *:th if(u(fn_validate),sdb(do,v(SDB),10,secure(%2),secure(%3)))
&SHI_ALLOC $Engineering=$shi* alloc* * * * *:th if(u(fn_validate),sdb(do,v(SDB),8,secure(%2),secure(%3),secure(%4),secure(%5)))
&STAT $Engineering=$stat*:th if(u(fn_validate),sdb(sta,v(SDB),2))
&TAC_ALLOC $Engineering=$tac* alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),9,secure(%2),secure(%3),secure(%4)))
&TRAC_FREQ $Engineering=$trac* freq*:th if(u(fn_validate),sdb(do,v(SDB),47,secure(%1)))
&TRAN_FREQ $Engineering=$tran* freq*:th if(u(fn_validate),sdb(do,v(SDB),46,secure(%1)))
&WARP $Engineering=$warp *:th if(u(fn_validate),sdb(do,v(SDB),5,switch(secure(%0),max*,sdb(g,v(SDB),eng,war,max),-max*,neg(sdb(g,v(SDB),eng,war,max)),cru*,sub(sdb(g,v(SDB),eng,war,cru),0.000001),-cru*,neg(sub(sdb(g,v(SDB),eng,war,cru),0.000001)),secure(%0))))
&WEAP_ALLOC $Engineering=$weap* alloc* * * *:th if(u(fn_validate),sdb(do,v(SDB),9,secure(%2),secure(%3),secure(%4)))
```