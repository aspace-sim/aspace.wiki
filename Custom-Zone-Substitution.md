#Custom %z substitution for pennmush

= Introduction =

This is a custom %z substitution i wrote for ST:F a long time ago, i think sometime around 2004, it was so we didn't have zone() function calls all throughout the aspace softcode and any other thing we might create such as basebots.

It alters the pennmush parse.c file, but is pretty much harmless, yes everyone has access to it, but i don't see how that would be any kind of a problem, it isn't like someone can't do that with zone() anyway.

We used it right up to the end of ST:F around 2008/2009, last version ST:F was compiled against i believe was in the 1.8.0 sourcetree for PennMUSH.

= Details =

What you want to do, is open up parse.c in something like 'vi' or 'nano', and make the following changes:

Somewhere around line 1043 you should see a 'case x' substition, right after the 'break' for that one, you want to put the following:

(Between the 'break;' and 'default:')

{{{
case 'Z':
		case 'z':
		  /* BDV */
		  /* giving the location does not violate security
		   * since the object is the enactor */
		  nextc = **str;
		  if (!nextc) {
			  /* Give us the zone number and exit */
			  safe_dbref(Zone(Location(enactor)), buff, bp);
			  goto exit_sequence;
		  }
		  switch (nextc) {
			  case 'b':
			  case 'B':
				(*str)++; /* two characters. move pointer */
				  attrib = atr_get_noparent(Zone(Location(enactor)), "BOT");
				  if (!attrib)
					safe_str("#-1 NO BOT", buff, bp);
				  else
				  	safe_str(atr_value(attrib), buff, bp);
				  break;
			  case 'n':
			  case 'N':
				  (*str)++; /* two characters. move pointer*/
				  safe_str(Name(Zone(Location(enactor))), buff, bp);
				  break;
			  case '#':
				  (*str)++; /* two characters. move pointer */
				  safe_dbref(Zone(Location(enactor)), buff, bp);
				  break;
			  case 's':
			  case 'S':
				  (*str)++; /* two characters. move pointer */
				  attrib = atr_get_noparent(Zone(Location(enactor)), "SDB");
				  if (!attrib)
					safe_str("#-1 No SDB", buff, bp);
				  else
		    		 	safe_str(atr_value(attrib), buff, bp);
				  break;
			  default: 
				  /* Give us the zone number and exit */
				  safe_dbref(Zone(Location(enactor)), buff, bp);
				  break;
		  }
}}} 

Once you have made that change, save, go back to the root directory, recompile and all that jazz, restart your game, and you should have:

%z (the zone dbref# of the room you are in)
%z# (the same as above, just with a # cos that might make more sense to some people)
%zs (the SDB# of the zone of the room you are in. This is the SDB# of the space-object you are on basically.)
%zb (I created this one for our basebot system, it gets the dbref# of the basebot for the space-object you are on)
%zn (The name of the zone you are in)