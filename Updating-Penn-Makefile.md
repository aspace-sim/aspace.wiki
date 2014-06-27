#Information for how to update the Penn makefile.

## Patching Information 

add the following to the list of .c files in src/Makefile.in:

either straight after the 'warnings.c wild.c wiz.c' or on the next line.
new lines require a \ at the end of the line before them.
```
space_alert.c space_ansi.c \
space_balance.c space_border.c space_conf.c space_crypt.c space_error.c \
space_format.c space_get.c space_iterate.c \
space_log.c space_main.c space_misc.c space_nebula.c \
space_notify.c space_output.c space_put.c space_read.c space_report.c \
space_set.c space_status.c space_unparse.c space_utils.c \
space_variables.c space_write.c
```
Add the following to the list of .o files:

same set up as the .c files.
```
space_alert.o space_ansi.o \
space_balance.o space_border.o space_conf.o space_crypt.o space_error.o \
space_format.o space_get.o space_iterate.o \
space_log.o space_main.o space_misc.o space_nebula.o \
space_notify.o space_output.o space_put.o space_read.o space_report.o \
space_set.o space_status.o space_unparse.o space_utils.o \
space_variables.o space_write.o
```
Add the following to the very end of the  makefile.
```
space_alert.o: ../hdrs/space.h
space_ansi.o: ../hdrs/space.h
space_balance.o: ../hdrs/space.h
space_border.o: ../hdrs/space.h
space_conf.o: ../hdrs/space.h
space_crypt.o: ../hdrs/space.h
space_error.o: ../hdrs/space.h
space_format.o: ../hdrs/space.h
space_get.o: ../hdrs/space.h
space_iterate.o: ../hdrs/space.h
space_log.o: ../hdrs/space.h
space_main.o: ../hdrs/space.h
space_misc.o: ../hdrs/space.h
space_nebula.o: ../hdrs/space.h
space_notify.o: ../hdrs/space.h
space_output.o: ../hdrs/space.h
space_put.o: ../hdrs/space.h
space_read.o: ../hdrs/space.h
space_report.o: ../hdrs/space.h
space_set.o: ../hdrs/space.h
space_status.o: ../hdrs/space.h
space_unparse.o: ../hdrs/space.h
space_utils.o: ../hdrs/space.h
space_variables.o: ../hdrs/space.h
space_write.o: ../hdrs/space.h
space_alert.o: ../hdrs/externs.h
space_ansi.o: ../hdrs/externs.h
space_balance.o: ../hdrs/externs.h
space_border.o: ../hdrs/externs.h
space_conf.o: ../hdrs/externs.h
space_crypt.o: ../hdrs/externs.h
space_error.o: ../hdrs/externs.h
space_format.o: ../hdrs/externs.h
space_get.o: ../hdrs/externs.h
space_iterate.o: ../hdrs/externs.h
space_log.o: ../hdrs/externs.h
space_main.o: ../hdrs/externs.h
space_misc.o: ../hdrs/externs.h
space_nebula.o: ../hdrs/externs.h
space_notify.o: ../hdrs/externs.h
space_output.o: ../hdrs/externs.h
space_put.o: ../hdrs/externs.h
space_read.o: ../hdrs/externs.h
space_report.o: ../hdrs/externs.h
space_set.o: ../hdrs/externs.h
space_status.o: ../hdrs/externs.h
space_unparse.o: ../hdrs/externs.h
space_utils.o: ../hdrs/externs.h
space_variables.o: ../hdrs/externs.h
space_write.o: ../hdrs/externs.h
```