Contains all the code that is common amongst the consoles.

dbref 13 in stock DB.

```
@create $Console
@parent $Console=$Resource
@set $Console = SAFE
@set $Console = NO_COMMAND
@AHEAR $Console=th if(match(left arrived disconnected,%1),if(match(v(USER),%#),[name(%!,v(NAME))][oemit(%#,%n unmans [v(NAME)].)][pemit(%#,You unman [v(NAME)].)][lock(%!/USE,%!)][set(%!,USER:)][set(%#,CONSOLE:)][set(%!,LISTEN:)][set(%!,NO_COM)][set(%!,SENSOR_TYPE:)][set(%!,FIRE_TYPE:)][parent(%!,#21)]))
@set $Console/AHEAR=no_command
@DESCRIBE $Console=[ansi(b,%[)][ansi(c,v(NAME) is)]%b[ifelse(true(v(USER)),cat(ansi(c,manned by),ansi(hy,name(v(USER)))),ansi(c,unmanned))][ansi(c,%, and is in)]%b[ansi(hc,delete(first(name(parent(%!))),0,1))]%b[ansi(c,mode.)][ansi(b,%])]
@set $Console/DESCRIBE=no_command visual
&INSTALL $Console=$install *:@swi [true(match(%!,locate(%#,secure(%0),*)))][orflags(%#,W)][orflags(%!,W)][hastype(loc(%!),R)][orflags(zone(loc(%!)),+)][gt(get(zone(loc(%!))/SDB),0)]=10????,{@pem %#=Permission denied.},110???,{@pem %#=[v(NAME)] needs a Wizard bit.},1110??,{@pem %#=[name(loc(%!))] is not a room.},11110?,{@pem %#=[name(zone(loc(%!)))] is not a space object.},111110,{@pem %#=[name(zone(loc(%!)))] has no SDB number.},111111,{@set %!=safe;@set %!=!no_command;@set %!=monitor;@lock %!=%!;@lock/use %!=%!;@lock/zone %!=%!;@lock/enter %!=%!;@link %!=loc(%!);@parent %!=v(PARENT_OFF);&SDB %!=get(zone(loc(%!))/SDB);&SHIP %!=zone(loc(%!));&NAME %!=name(%!);&CONSOLES zone(loc(%!))=squish(iter(setunion(get(zone(loc(%!))/CONSOLES),%!),if(and(match(lparent(##),#13),match(get(##/SHIP),get(%!/SHIP))),##)));@pem %#=Installing [v(NAME)].}
&LIST_MODE $Console=$list mode*:@pem %#=[ansi(b,%[)][ansi(c,[v(NAME)] supports)]%b[iter(v(MODES),ansi(hy,capstr(lcstr(##))),,ansi(c,%,%b))]%b[ansi(c,modes.)][ansi(b,%])]
&MODE $Console=$MODE *:th ifelse(strcat(setq(0,extract(v(PARENTS),match(u(#12/MODES),grab(u(MODES),secure(%0)*)),1)),t(%q0)),ifelse(match(parent(%!),%q0),pemit(%#,ansi(r,cat(v(NAME),is already in,delete(name(%q0),0,1),mode.))),strcat(pemit(%#,strcat(ansi(b,%[),ansi(c,v(NAME) is now in)%b,ansi(hy,delete(name(%q0),0,1))%b,ansi(c,mode.),ansi(b,%]))),parent(%!,%q0))),pemit(%#,ansi(r,v(NAME) does not support that mode.)))
&NAME $Console=Generic Console 1
&TEXT $Console=$text *:th if(u(fn_full_validate),u(fn_all_console_cmd,v(SHIP),"[secure(%0)]"))
&UNMAN $Console=$unman*:th [name(%!,v(NAME))][oemit(%#,%n unmans [v(NAME)].)][pemit(%#,cat(You unman,v(NAME)).)][lock(%!/USE,%!)][set(%!,USER:)][set(%#,CONSOLE:)][set(%!,LISTEN:)][set(%!,NO_COM)][set(%!,SENSOR_TYPE:)][set(%!,FIRE_TYPE:)][parent(%!,#21)]
```