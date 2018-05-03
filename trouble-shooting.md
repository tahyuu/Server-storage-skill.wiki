## Why no test items shows in test list
 because the part number is not correct from flexflow. ie there is no part number.

## Why the nvt didn't update when the test going, even if we changed model, the server can't show correct message either.
because there is some mistake in uts.cfg. somebody added new entries eralier
if you execute ntv -L command then 07_01 and a few other items are listed twice
but file format was wrong and entry 55 and pointed to 19 --> same username 07_01
and restarted the daemon.and data got written to shared memory, but shared memory keeps these values,so i need to overwrite them,you need to reboot the server to clear SHM