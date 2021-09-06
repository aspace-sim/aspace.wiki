## Introduction

ASpace sports a new borders system for dynamically adding, editing and deleting borders on the fly without the need to recompile penn and @shutdown/reboot the game.

The only caveat with this system is that you must add borders numerically starting from 1 and increasing. if you skip a number it, borders may not work properly. 
You do -not- need to add an Unclaimed/Neutral territory. I mean, you can. But you don't need to anymore.

You -can- nest borders safely without a problem:

E.g. You might have a border called 'Earth', a border called 'Sol' and a border called 'Terran Confederation'. They do not need to be ordered in any specific way, other than the above note about not skipping border numbers.

## Function Information

The following are the functions that allow all this to work. Eventually functions may appear that allow you to insert a border into the list before an existing one without having to do anything else, but for now these will suffice.

```
border(add,<border_id>,<name>,<universe/space>, <radius>, <x>, <y>, <z>)
```
Adds a new border with the appropriate name, in the universe specified. Coordinates are in SU not parsec.
Note: A universe of '0' indicates the border is visible in ALL universes.

```
border(edit,<border_id>,<name|space|radius|x|y|z>,<new value>)
```
Allows a border to be edited in-place. This will force an up_empire() call on all space objects.

```
border(delete,<border_id>)
```
Deletes a border specified by <border_id>. Note that things will get wonky if you leave an empty border number above 1 and below your maximum number. This will also force an up_empire() call on all space objects.


```
border(list)
```
Lists all the borders in the system, the list will look very similar to sdb(status,sdb,18)


Borders are not saved across reboots, so you will need to have an @startup add them to the system each time.

We use something like this on ATS:

```
@@ Space Borders (#28)
@create Space Borders
@STARTUP Space Borders=th null(null(iter(lattr(%!/BORDER_*),border(add,after(%i0,_),extract(setr(0,xget(%!,%i0)),2,1,|),extract(%q0,3,1,|),extract(%q0,4,1,|),extract(%q0,5,1,|),extract(%q0,6,1,|),extract(%q0,7,1,|))))
&BORDER_1 Space Borders=1|Orion|1|5.0|-29029404898208.9|23759581431.5|-419649470139.9
&BORDER_2 Space Borders=2|Pryan|1|5.0|-29383643878458.9|-226930061139.9|-107078217748.7
&BORDER_3 Space Borders=3|Bajoran|1|5.0|-28776689375154.8|684090738200.5|-139163248952.8
&BORDER_4 Space Borders=4|Breen|1|5.0|-28931299450284.6|626854269441.8|-142809006862.6
&BORDER_5 Space Borders=5|Demilitarized|1|20.0|-28577673391833.3|766570472353.2|50670789203.7
&BORDER_6 Space Borders=6|Tholian|1|40.0|-28104015577556.0|-894841290384.0|-30856596220.0
&BORDER_7 Space Borders=7|Gorn|1|80.0|-28597721117078.0|-1018267675264.0|246852769761.0
&BORDER_8 Space Borders=8|Cardassian|1|100.0|-28813717290619.0|956554482824.0|61713192440.0
&BORDER_9 Space Borders=9|Ferengi|1|100.0|-27702879826694.0|802271501723.0|-154282981100.0
&BORDER_10 Space Borders=10|Romulan|1|120.0|-29245709637701.0|-709701713063.0|30856596220.0
&BORDER_11 Space Borders=11|Klingon|1|160.0|-29554275599903.0|370279154641.0|-277709365981.0
&BORDER_12 Space Borders=12|Borg|1|240.0|0.0|-28381724943537.0|0.0
&BORDER_13 Space Borders=13|Dominion|1|240.0|20056787543092.0|20056787543092.0|0.0
&BORDER_14 Space Borders=14|Federation|1|240.0|-28381724943537.0|0.0|0.0
```