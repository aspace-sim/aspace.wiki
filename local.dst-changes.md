local.dst only gets used if local.c doesn't exist.  If you have no changes to local.c that you're keeping, remove it before continuing.  If your local.dst and local.c are the same, do what you wish, but if you edit local.dst you MUST remove local.c for local.dst to be copied to local.c, PennMUSH's build will NOT clobber local.c

Add the following include file to local.dst:

```
/** Required to call all space functions */
#include "space.h"
```

Add the following to local_startup():

```
(void) initSpace(); /**< ASpace Related */
```

Change in local_startup():

```
#if 0
```

to:

```
#if 1
```

In at least PennMUSH 1.8.8 there's a couple #if 0's in local_startup - you only need to enable (change to #if 1) the first one which sets a 1 second timer for ASpace.

Add the following to local_dump_database():

```
(void) dump_space(GOD); /**< ASpace Related */
```

Add the following to local_shutdown():

```
(void) dump_space(GOD); /**< Aspace Related */
```

Add the following to local_timer():

```
(void) do_space_db_iterate(); /**< ASpace Related */
```