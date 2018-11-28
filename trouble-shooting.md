## Why no test items shows in test list
 because the part number is not correct from flexflow. ie there is no part number.

## Why the nvt didn't update when the test going, even if we changed model, the server can't show correct message either.
because there is some mistake in uts.cfg. somebody added new entries eralier
if you execute ntv -L command then 07_01 and a few other items are listed twice
but file format was wrong and entry 55 and pointed to 19 --> same username 07_01
and restarted the daemon.and data got written to shared memory, but shared memory keeps these values,so i need to overwrite them,you need to reboot the server to clear SHM

### Why Can't stop the uts_daemon, uts_daemon should start with utssrc
```
GDLLX021_utssrc:0:u2/utssrc/ntv> ps -ef | grep uts.d
gcnbmb0+  61449      1  0 08:03 pts/1    00:00:00 /u2/utssrc/bin/uts/en/uts.d -D -E /u2/utssrc/ntv/utsd.err
utssrc    63220  61723  0 08:11 pts/0    00:00:00 grep --color=auto uts.d
GDLLX021_utssrc:0:u2/utssrc/ntv> su
Password:
[root@GDLLX021:/u2/utssrc/ntv ] # kill -9 61449
[root@GDLLX021:/u2/utssrc/ntv ] # exit
GDLLX021_utssrc:0:u2/utssrc/ntv> uts_daemon start

#I> UTS-Daemon (uts.d) is started.
GDLLX021_utssrc:0:u2/utssrc/ntv> ps -ef | grep uts.d
utssrc    63538      1  0 08:14 pts/0    00:00:00 /u2/utssrc/bin/uts/en/uts.d -D -E /u2/utssrc/ntv/utsd.err
utssrc    63580  61723  0 08:14 pts/0    00:00:00 grep --color=auto uts.d

```
