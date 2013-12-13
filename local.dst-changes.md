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