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

### UTS User Can't login
```
#F>-- sprofile ---------------------------
#F> ERROR:
#F> Login cannot be continue 4!
#F>--------------------------------------

#I>--------------------------------------------
#I> Press<RETURN> to continue
#I>--------------------------------------------
```
```
$UTS/adm/uts.cfg不能有空白行,否则也会报以上错误。修改完成后需要uts_daemon stop， uts_daemon start
$UTS/adm/uts.cfg is wrong. You have duplicate entries: 51,52,53

TP050|  dmnux112  dcnbmb23_03  050  1000002  17   x   pty
TP051|  dmnux112  dcnbmb24_01  051  1000002  18   x   pty
TP052|  dmnux112  dcnbmb24_02  052  1000002  19   x   pty
TP053|  dmnux112  dcnbmb24_03  053  1000002  20   x   pty
TP051|  dmnux112  dhskdpb01_01 051  1000002  21   x   pty
TP052|  dmnux112  dhskfcb01_01 052  1000002  22   x   pty
TP053|  dmnux112  dhsksub01_01 053  1000002  23   x   pty
TP054|  dmnux112  dhsksft01_01 054  1000002  24   x   pty

```

### when do mprime_tst show error as below. we need disable the ERROR global event
```
#F>-----------------------------------------------------------------------------
#F> [Tu 16.07.2019 13:42:36]
#F>-----------------------------------------------------------------------------
#F> E R R O R    2 7 2      EVENT (ERROR MESSAGE) IDENTIFIED
#F>
#F> Appl-file....: cpu/mprime_tst.dia
#F> Event........: [Error]
#F> Event-file...: /u2/utssrc/family/LOTUS/testrel/LOTUS_D1/build/dia/inc/error.inc, line 18, ID ERROR
#F> Input........: [ROOT> ]
#F> Input-file...: /u2/utssrc/family/LOTUS/testrel/LOTUS_D1/build/dia/lib/config.lib, line 369
#F>
#F> Info:
#F> Global unknown error event!
#F>--------------------------------------------------------------- AH ----------

```
```
dmnux112_utssrc:0:testrel/LOTUS_D1/custom> diff dia/lib/config.lib ../generic/dia/lib/config.lib
365,367d364
<     event -d FAIL
<     event -d ERROR
<
397a395,396
>     event -d FAIL
>
402d400
<     event -e ERROR


```