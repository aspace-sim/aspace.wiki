# Random functions

### Header Function
```
localize([setq(w,if(t(%3),%3,max(width(%#),45)))][if(gt(%qw,45),[setq(c,ansi(if(t(%4),%4,Cx),:))][setq(l,lmath(sub,%qw [if(%0,3,2)] [strlen(%0)] [strlen(%1)]))][if(  lte(%ql,0),setq(l,0))]%0[if(not(match(%0,)),%b)]%qc %1[rjust(%2 %qc,%ql)],#-1 LENGTH MUST BE GREATER THAN 45)])
```

### Prefix Function
```
[if(%2,[ansi(wh,%2)],[ansi(wh,ST:F)])] [ansi(if(%1,%1,xC),:)] %0
```

### Installation

**Change <gamename> to whatever you want**

```
@create Master Function Object
@set Master Function Object=WIZARD
@power Master Function Object=no_pay
&FUN`HEADER Master Function Object = localize([setq(w,if(t(%3),%3,max(width(%#),45)))][if(gt(%qw,45),[setq(c,ansi(if(t(%4),%4,Cx),:))][setq(l,lmath(sub,%qw [if(%0,3,2)] [strlen(%0)] [strlen(%1)]))][if(  lte(%ql,0),setq(l,0))]%0[if(not(match(%0,)),%b)]%qc %1[rjust(%2 %qc,%ql)],#-1 LENGTH MUST BE GREATER THAN 45)])
&FUN`PREFIX Master Function Object = [if(%2,[ansi(wh,%2)],[ansi(wh,<gamename>)])] [ansi(if(%1,%1,xC),:)] %0

@function header=Master Function Object, FUN`HEADER
@function prefix=Master Function Object, FUN`PREFIX
```