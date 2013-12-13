## Console Resource Object

This is the console resource object. 

dbref 12 on a stock aspace db.

```
@create $Resource
@link $Resource = #0
@chzone $Resource = #10
@set $Resource = WIZARD
@set $Resource = SAFE
@set $Resource = NO_COMMAND
&CMD_FIRE_TYPE $Resource=strcat(setq(0,match(Shields Engines Weapons Sensors Reactors Hull,%0*)),set(%@,FIRE_TYPE:%q0),pemit(%#,cat(Weapon targetting mode:,extract(Normal Shields Engines Weapons Sensors Reactors Hull,inc(get(%@/FIRE_TYPE)),1))))
&CMD_SENSOR_TYPE $Resource=if(isnum(%0),strcat(set(%@,SENSOR_TYPE:[abs(%0)]),pemit(%#,Sensors now showing only contact [get(%@/SENSOR_TYPE)].)),strcat(set(%@,SENSOR_TYPE:[extract(<All> Ship Base Planet Anomaly Star Other,inc(match(ship base planet anomaly star other,%0*)),1)]),pemit(%#,Sensors now showing only type: [get(%@/SENSOR_TYPE)].)))
&FIX_CARGO $Resource=sdb(p,get(%0/SDB),min(sdb(g,get(%0/SDB),str,car,hol),sum(iter(lcon(%0),sdb(g,get(##/SDB),str,dis)))),str,car,mas)
&FIX_CONSOLES $Resource=[set(get(%0/SHIP),CONSOLES:[setdiff(get(get(%0/SHIP)/CONSOLES),%0)])][set(%0,SHIP:[setr(0,zone(room(%0)))])][set(%0,SDB:[get(%q0/SDB)])][set(%q0,CONSOLES:[setunion(%0,iter(get(%q0/CONSOLES),if(and(match(lparent(##),#13),match(get(##/SHIP),%q0)),##)))])]
&FN_ALL_CONSOLE_CMD $Resource=pemit(iter(get(%0/CONSOLES),get(##/USER)),[ansi(b,%[)][ansi(hy,name(%#))][ansi(b,%]--%[)][ansi(c,%1)][ansi(b,%])])
&FN_ANSI_CMD $Resource=[ansi(b,%[)][ansi(hy,name(%#))][ansi(b,%]--%[)][ansi(c,%0)][ansi(b,%])]
&FN_ANSI_RED $Resource=ansi(r,%0)
&FN_CONSOLE_CMD $Resource=pemit(iter(get(%0/CONSOLES),if(match(%1,parent(##)),get(##/USER))),[ansi(b,%[)][ansi(hy,name(%#))][ansi(b,%]--%[)][ansi(c,%2)][ansi(b,%])])
&FN_CONSOLE_PEMIT $Resource=pemit(iter(get(v(SHIP)/CONSOLES),switch(match(%0,parent(##)),1,get(##/USER))),%1)
&FN_FULL_VALIDATE $Resource=switch([not(get(%@/LOCKED))][t(sdb(get,get(%@/SDB),sta,act))][not(sdb(get,get(%@/SDB),sta,cri))],0??,pemit(%#,ansi(r,Console commands are locked out.))0,10?,pemit(%#,ansi(r,name(get(%@/SHIP)) systems are inactive.))0,110,pemit(%#,ansi(r,Controls are inoperative.))0,111,1)
&FN_HEADER $Resource=[ansi(hb,---%[)][ansi(hy,%0)][ansi(hb,%][repeat(-,[sub(74,strlen(%0))])])]
&FN_HEADER2 $Resource=[ansi(b,---%[%b)][ansi(c,%0)][ansi(b,%b%][repeat(-,[sub(72,strlen(%0))])])]
&FN_ISBUILDER $Resource=if(elock(v(SHIP)/zone),%#),1,pemit(%#,u(fn_ansi_red,u(msg_denied))))
&FN_MAN $Resource=[lock(%0/USE,%1)][name(%0,get(%0/NAME) <[name(%1)]>)][oemit(loc(%0)/%1,name(%1) mans [get(%0/NAME)].)][parent(%0,#21)][pemit(%1,You man [get(%0/NAME)].)][set(%1,CONSOLE:%0)][set(%0,FIRE_TYPE:)][set(%0,LISTEN:* has *.)][set(%0,!NO_COM)][set(%0,SENSOR_TYPE:)][set(%0,USER:%1)][set(get(%0/SHIP),MAN:[cat(%1,extract(get(get(%0/SHIP)/MAN),1,9))])]
&FN_MISC_POWER $Resource=mul(sdb(get,v(SDB),allo,misc),sdb(get,v(SDB),pow,tot))
&FN_RELIEVE $Resource=if(or(orflags(get(%0/USER),g),hastype(get(%0/USER),T)),lock(%0/USE,%1)[name(%0,get(%0/NAME) <[name(%1)]>)][oemit(loc(%0)/%1,name(%1) relieves [name(get(%0/USER))] and mans [get(%0/NAME)].))][parent(%0,#21)][pemit(%1,You relieve [name(get(%0/USER))] and man [get(%0/NAME)].)][set(%1,CONSOLE:%0)][set(%0,FIRE_TYPE:)][set(%0,LISTEN:* has *.)][set(%0,!NO_COM)][set(%0,SENSOR_TYPE:)][set(get(%0/USER),CONSOLE:)][set(%0,USER:%1)],pemit(%1,name(get(%0/USER)) is currently manning [get(%0/NAME)].))
&FN_SHIP_ACTIVE $Resource=sdb(get,v(SDB),stat,active)
&FN_SHIP_CRIPPLED $Resource=sdb(get,v(SDB),stat,crip)
&FN_SORT $Resource=sort(%0,a)
&FN_SUBHEADER $Resource=[ansi(c,iter(%0,ljust(before(##,-),after(##,-)),|))]%r[ansi(b,iter(%0,repeat(-,after(##,-)),|))]
&FN_UNMAN $Resource=[lock(%0/USE,%0)][name(%0,get(%0/NAME))][oemit(loc(%0)/%1,name(%1) unmans [get(%0/NAME)].)][parent(%0,#21)][pemit(%1,You unman [get(%0/NAME)].)][set(%1,CONSOLE:)][set(%0,FIRE_TYPE:)][set(%0,LISTEN:)][set(%0,NO_COM)][set(%0,SENSOR_TYPE:)][set(%0,USER:)]
&FN_VALIDATE $Resource=switch(strcat(t(get(%@/LOCKED)),or(1,hastype(%#,T))),1?,pemit(%#,u(fn_ansi_red,u(msg_locked))),00,pemit(%#,u(fn_ansi_red,u(msg_stupid))),01,1)
&MODE $Resource=$mode *:th ifelse(v(LOCKED),pemit(%#,ansi(r,Console commands are locked out.)),if(setq(0,extract(u(#12/PARENTS),match(u(#12/MODES),grab(v(MODES),secure(%0)*)),1))%q0,ifelse(member(parent(%!),%q0),pemit(%#,ansi(r,[v(NAME)] is already in [name(%q0)] mode.)),ifelse(or(setinter(get(%q0/SKILLS),get(%#/SKILLS)),hastype(%#,T),not(get(%q0/SKILLS))),pemit(%#,ansi(b,%[)[ansi(c,v(NAME) is now in)] [ansi(hy,name(%q0))] [ansi(c,mode)][ansi(b,])])[parent(%!,%q0)],pemit(%#,ansi(r,You do not have the necessary skill.)))),pemit(%#,ansi(r,v(NAME) does not support that mode.))))
&MODES $Resource=command communications engineering helm monitor navigation operations science security tactical transporter weapons damage shuttle fighter inactive off
&MSG_CRIPPLED $Resource=Controls are inoperative.
&MSG_DENIED $Resource=Permission denied. You are not on the [name(v(SHIP))] @lock/zone.
&MSG_INACTIVE $Resource=name(%0) systems are inactive.
&MSG_LOCKED $Resource=The console functions are locked.
&MSG_STUPID $Resource=You have no idea how to do that.
&PARENTS $Resource=#20 #17 #25 #14 #20 #14 #16 #19 #23 #15 #22 #15 #18 #24 #24 #21 #21
&PARENT_COMMAND $Resource=#16
&PARENT_COMMUNICATIONS $Resource=#17
&PARENT_DAMAGE $Resource=#18
&PARENT_ENGINEERING $Resource=#25
&PARENT_FIGHTER $Resource=#24
&PARENT_HELM $Resource=#14
&PARENT_INACTIVE $Resource=#21
&PARENT_MASTER $Resource=#13
&PARENT_MONITOR $Resource=#20
&PARENT_NAVIGATION $Resource=#14
&PARENT_OFF $Resource=#21
&PARENT_OPERATIONS $Resource=#16
&PARENT_SCIENCE $Resource=#19
&PARENT_SECURITY $Resource=#23
&PARENT_SHUTTLE $Resource=#24
&PARENT_TACTICAL $Resource=#15
&PARENT_TRANSPORTER $Resource=#22
&PARENT_WEAPONS $Resource=#15
```

The PARENT_ attributes contain the dbref# of the console parent for that type.

The PARENTS attribute contains the dbref# of all the console parents