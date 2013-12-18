Installation:

* test
* test2
* test3

Download the latest tarball (it only contains what was in SVN) into the penn root directory and extract it, it will put all necessary hdr and .c files for aspace into their respective directories.
Then follow the wiki entries for changing the Makefile.in and local.dst/local.c file.
Once that is all done, re-run the pennmush 'configure' script and recompile.
@shutdown/reboot your game (if it is running) or start the game up and you should be all good to go.
Aspace releases no longer come with a stock db, the wiki page has all the necessary stuff you need to create your own DB (a part from classes)
Functions:

```consolemsg(<sdb>,<list of modes>,<message to send>)``` 

Sends messageto all consoles in the modes listed on the spaceobject with sdbnum of sdb.

Features:

Six-shield configuration system - Existing space objects need to have their ALLOCATE attribute updated with two additional values, and the SHIELD attribute needs four additional values (two more for shield.active and two more for shield.damage).

Landing and Docking bay doors - Makes it so that a ship can't undock/launch/land/dock unless the space-object it is attempting to enter/leave has the bay doors open. The door status is on STATUS attribute of a space object in field 8 for open_landing and field 9 for open_docking. Operations status report was updated to show this information, and it is viewable on contacts with a detailed sensor report. Commands will have to be added to appropriate console modes. sdb(do,sdbnum,24,<1|0>) for docking bay doors, and 25 for landing bay doors.

Fixes:

Minor fixes to space_read.c for beams and missiles.