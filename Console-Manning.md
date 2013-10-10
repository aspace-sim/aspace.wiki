# Introduction 

Add this softcode to an object in the master room, make sure everybody can use it.

# Details 

```
&CMD_MAND $MUSH Globals=$man *:th if(and(setr(0,locate(%#,secure(%0),Tn)),match(lparent(%q0),#13)),if(or(hastype(%#,P),and(hastype(%#,T),orflags(%#,r),gt(sdb(g,get(%q0/SDB),str,typ),1)),orflags(%#,W)),[if(xget(%#,CONSOLE),ulocal(#12/fn_unman,xget(%#,CONSOLE),%#))][if(xget(%q0,USER),ulocal(#12/fn_relieve,%q0,%#),ulocal(#12/fn_man,%q0,%#))][ulocal(#12/fix_consoles,%q0)],pemit(%#,ansi(r,Permission denied.))),pemit(%#,Huh?%b%b%(Type "help" for help.%)))
```

\`#12 = Console Resource object
\`#13 = Console Parent object