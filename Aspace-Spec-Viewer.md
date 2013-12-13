This is the aspace spec viewer that we use on ST:F, it was originally coded up by Krenath.

\#979 is the class box which stores the other class boxes that have the actual specs in them.

eg: Class Box->Klingon Empire Box->b'Rel Class Ship

```
@create Spec Viewer
@set Spec Viewer = WIZARD
@set Spec Viewer = SAFE
&CMD_VIEW Spec Viewer=$view *:th [setq(0,edit(iter(lcon(#979),edit(locate(##,trim(%0),TXia),#-1,)),%b,))][if(not(t(%q0)),nspemit(%#,Not a valid class.),u(spectochar,%q0,%#))]
@DESCRIBE Spec Viewer=%r[header(eff(fade,config(mud_name),b),[ansi(hg,Available Classes)],Spec Viewer,,Gx)]%r%r[ansi(nw,table(u(v.shiplist),19,76,|,))]%R%R[header(%?,[ansi(c,Type)]%b[ansi(hy,VIEW <name>)]%b[ansi(c,to view a class.)],,,Gx)]%r
@set Spec Viewer/DESCRIBE=no_command visual prefixmatch public nearby
&.NOTE Spec Viewer=New code by Krenath.
&SPECTOCHAR Spec Viewer=th [nspemit(%#,{[prefix(ansi(hc,[name(%0)] Class),,ansi(hw,Class Viewer))]%r[align(>6 18 >10 3,ansi(hy,Owner:),last(name(parent(%0))),ansi(hy,Min. Crew:),first(u(%0/crew_required),/))]%r[ansi(hy,Tactical:)]%r[align(>15 17 >31 14,ansi(hw,Shields:),[fdiv(extract(setr(0,xget(%0,SHIELD)),2,1),extract(%q0,1,1))]:[extract(%q0,2,1)],ansi(hw,Overall Firepower ([LMath(Mean,Cat(U(%0/BEAM_RECYCLE),U(%0/MISSILE_RECYCLE)))]s):),[Add(If(HasAttr(%0,BEAM_DAMAGE),Mul(LMath(Add,Cat(U(%0/BEAM_COST),U(%0/BEAM_BONUS))),Div(60,LMath(Mean,U(%0/BEAM_RECYCLE)))),0),If(HasAttr(%0,MISSILE_DAMAGE),Mul(LMath(Add,Cat(U(%0/MISSILE_COST),U(%0/MISSILE_BONUS))),Div(60,LMath(Mean,U(%0/MISSILE_RECYCLE)))),0))]%bGW)]%r[align(>15 17 >31 14,ansi(hw,Superstructure:),[extract(xget(%0,STRUCTURE),5,1)]([mul(extract(xget(%0,STRUCTURE),5,1),extract(xget(%0,TECHNOLOGY),8,1))]) SS,ansi(hw,Overall Volley:),[Add(If(HasAttr(%0,BEAM_DAMAGE),LMath(Add,Cat(U(%0/BEAM_COST),U(%0/BEAM_BONUS))),0),If(HasAttr(%0,MISSILE_DAMAGE),LMath(Add,Cat(U(%0/MISSILE_COST),U(%0/MISSILE_BONUS))),0))] GW)]%r%r[ansi(hy,Engine:)]%r[align(>18 19 >12 12,ansi(hw,Matter/Antimatter:),[extract(xget(%0,MAIN),4,1)] GW,ansi(hw,Fusion:),[extract(xget(%0,AUX),4,1)] GW)]%r[align(>18 19 >12 12,ansi(hw,Batteries:),[extract(xget(%0,BATT),4,1)] GW,ansi(hw,Warp Cruise:),[fdiv([round(sqrt(fdiv(mul(extract(xget(%0,MAIN),4,1),9.9),extract(xget(%0,MOVEMENT),5,1))),2)],2)])]%r[align(>18 19,ansi(hw,Warp Max:),[fdiv([round(sqrt(fdiv(mul(extract(xget(%0,MAIN),4,1),add(mul(.1,extract(xget(%0,TECHNOLOGY),7,1)),9.9)),extract(xget(%0,MOVEMENT),5,1))),2)],2)])]%r[prefix(%?)]%r
&V.SHIPLIST Spec Viewer=squish(iter(lcon(#979),[iter(lcon(##),[if(u([itext(0)]/Simulator),name([itext(0)]))],,|)],,|),|)
&V.SHIT Spec Viewer=squish(iter(lcon(#979),if(u(##/Simulator),name(##),|),|)
```