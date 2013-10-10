#Custom %z substitution for pennmush

# Introduction

This is a custom %z substitution i wrote for ST:F a long time ago, i think sometime around 2004, it was so we didn't have zone() function calls all throughout the aspace softcode and any other thing we might create such as basebots.

It alters the pennmush parse.c file, but is pretty much harmless, yes everyone has access to it, but i don't see how that would be any kind of a problem, it isn't like someone can't do that with zone() anyway.

We used it right up to the end of ST:F around 2008/2009, last version ST:F was compiled against i believe was in the 1.8.0 sourcetree for PennMUSH.

# Details

What you want to do, is open up parse.c in something like 'vi' or 'nano', and make the following changes:

Somewhere around line 1043 you should see a 'case x' substition, right after the 'break' for that one, you want to put the following:

(Between the 'break;' and 'default:')

`this is code`

Once you have made that change, save, go back to the root directory, recompile and all that jazz, restart your game, and you should have:

%z (the zone dbref# of the room you are in)
%z# (the same as above, just with a # cos that might make more sense to some people)
%zs (the SDB# of the zone of the room you are in. This is the SDB# of the space-object you are on basically.)
%zb (I created this one for our basebot system, it gets the dbref# of the basebot for the space-object you are on)
%zn (The name of the zone you are in)