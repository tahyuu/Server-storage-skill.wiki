# Welcome to the Server Storage Sill wiki!</br>
----
### Where is the UTS Install image</br>
```
https://flex.ent.box.com/s/g5gj9ka8v82uvuvw3gfa3wgtq3w4bmdz
```
### How to create a new project.
. 1, create a new dictionary for new project.
```
cd /u2/utssrc/family
mkdir SILKROAD
```
. 2, update the file sdclx001.sprofile.ful to add information for SILKROAD. <br>
. 3, login with utssrc and then select SILKROAD<br>
. 4, create test real, as follow.<br>
```
uts_create_devrel
SILKROAD_L1
your.name
yong.email@xxx.com
you description
``` 
5, it will download the program from http://git@sacvl112.sac.flextronics.com:7990/scm/ugr/generic-server.git. all the step are automatically
### How to get uts core
```
git clone http://git@sacvl112.sac.flextronics.com:7990/scm/uts/uts-rel.git /u2/utssrc
git submodule init
git submodule update
```
### How to change color for NTV
update file in /srv/www/cgi-bin/web_icmd/web_icmd.cfg

### How to create boot os.
please remember that disable the selinux