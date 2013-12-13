## Introduction

ASpace sports a new borders system for dynamically adding, editing and deleting borders on the fly without the need to recompile penn and @shutdown/reboot the game.

The only caveat with this system is that it does require that 'Unclaimed' space be the last one in the database, the original system had the same requirement however the new one requires you to delete that border before adding new ones in.

You can also put borders inside borders, however like the 'Unclaimed' space border, the smaller borders have to appear in the list before the outer border.

Eg. You might have a border called 'Earth', a border called 'Sol' and a border called 'Terran Confederation'. In this scenario, Earth must appear in the list before Sol, and Sol must appear in the list before 'Terran Confederation', otherwise things will get out of whack.

## Function Information

The following are the functions that allow all this to work. Eventually functions may appear that allow you to insert a border into the list before an existing one without having to do anything else, but for now these will suffice.

```
border(add,<border_id>,<name>,<radius>,<x>,<y>,<z>)
```
Adds a new border. NB: X, Y and Z are in SU. The 'border_id' that you provide is required for editing and deleting borders.

Alter the border attributes with the <new value>. NB: X, Y and Z are in SU.
```
border(edit,<border_id>,<name|radius|x|y|z>,<new value>)
```

Deletes the border from the system.
```
border(delete,<border_id>)
```

Lists all the borders in the system, the list will look very similar to sdb(status,sdb,18)
```
border(list)
```

NB: The 'border_id' in border(add) does not currently do error checking, so please do not try to add a new border using an existing border_id.

Borders are not saved across reboots, so you will need to have an @startup add them to the system each time.

On ST:F we use the following:

```
th iter(lattr(#27600/border_*),border(add,extract(%i0,2,1,_),extract(u(#27600/%i0),1,1,|),extract(u(#27600/%i0),2,1,|),extract(u(#27600/%i0),3,1,|),extract(u(#27600/%i0),4,1,|),extract(u(#27600/%i0),5,1,|))
```

\#27600 looks like the following:

```
Border master(#27600TV)
Type: THING Flags: VISUAL
Owner: STF-Royal(#13283PIWXrACM~)  Zone: *NOTHING*  Pennies: 10
Parent: *NOTHING*
Powers: 
Warnings checked: 
Created: Fri Jan 09 23:55:52 2009
Last Modification: Wed Feb 18 02:10:25 2009
BORDER_1 [#6]: Terran|7.0|-28307977141382.1|0.0|-37716017559.8
BORDER_10 [#6]: Vulcan - Wassaga|2|-28321240592817.894531|135789269236.627304|-3105462235.014257
BORDER_11 [#6]: Vulcan - Swana|2|-28493915904545.117188|-125685094203.769928|16943359823.287138
BORDER_12 [#6]: Terran - Vega|1|-28208328182042.515625|-457633343991.582886|41473709409.249908
BORDER_13 [#6]: Andorian - Weytahn|1|-28316342364617.441406|268146906812.660919|-43782424376.760292
BORDER_14 [#6]: Andorian - Sirius|1|-28228814543779.382812|-11336713451.280380|-5868893744.474896
BORDER_15 [#6]: Romulan - Barolia|1|-28829950422587.183594|516780102175.703735|-39302046605.595589
BORDER_16 [#6]: Romulan - Aurora|1|-29054571000886.242188|706616053441.264893|-3085659622.014257
BORDER_17 [#6]: Romulan - Ares|1|-28934230275627.687500|947479557876.075806|-9534688232.024054
BORDER_18 [#6]: Xyrillian|1|-27966875984126.218750|292057683223.649414|7405583092.834216
BORDER_19 [#6]: Rigellian|1|-28206840512658.128906|290567309626.216553|-112558691704.703262
BORDER_2 [#6]: Vulcan|12.0|-28342323618634.8|57217386371.0|-26203421510.1
BORDER_20 [#6]: (Unclaimed)|15000.0|0|0|0
BORDER_3 [#6]: Andorian|12.0|-28150809068534.8|167825941181.7|-3671934950.1
BORDER_4 [#6]: Nausicaan|3.0|-28075120923666.4|-402515040712.8|56893392110.6
BORDER_5 [#6]: Tellarite|3.0|-28286809516375.1|-140079689860.5|50324022775.4
BORDER_6 [#6]: Klingon|20.0|-28213327618136.5|794517239093.5|-71649016423.1
BORDER_7 [#6]: Suliban|5.0|-27988981649658.3|83596690479.6|52672209747.7
BORDER_8 [#6]: Orion|5.0|-28240515365066.0|579934297659.4|-71855755617.8
BORDER_9 [#6]: Romulan|15.0|-28867086322252.6|718341560004.9|-5554187319.6
Home: Nothing(#0RLQWX)
Location: STF-Royal(#13283PIWXrACM~)
```