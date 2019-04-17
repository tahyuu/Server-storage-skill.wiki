# Welcome to the Server Storage Sill wiki!</br>
----
### Where is the UTS Install image</br>
```
https://flex.ent.box.com/s/g5gj9ka8v82uvuvw3gfa3wgtq3w4bmdz
```
### How to create a new project.
* 1, create a new dictionary for new project.
```
cd /u2/utssrc/family
mkdir SILKROAD
```
* 2, update the file sdclx001.sprofile.ful to add information for SILKROAD. <br>
* 3, login with utssrc and then select SILKROAD<br>
* 4, create test real, as follow.<br>
```
uts_create_devrel
SILKROAD_L1
your.name
yong.email@xxx.com
you description
``` 
* 5, login to the bitbuket, in url you will see the username and password http://xxxxxx@sacvl112.sac.xxxxxxxx.com:7990/scm/uc/lotus.git. you can config it to the .git/config
* 6, it will download the program from http://git@sacvl112.sac.flextronics.com:7990/scm/ugr/generic-server.git. all the step are automatically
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



```
http://172.30.204.133//cgi-bin/web_icmd/utslog.pl?config_file=web_icmd.cfg&host=dmnux112&user=dcnbmb04_01&function=logfile&lines=900&file=userconf.tst.gp
MP-00033236-010|1
http://172.30.204.133//cgi-bin/web_icmd/utslog.pl?config_file=web_icmd.cfg&host=dmnux112&user=dcnbmb04_01&function=logfile&lines=900&file=userconf.gp
GOLD-PARTS-MB-TEST|1
MP-00031626-002|0
MP-00031671-000|0
MP-00031671-002|4
MP-00031673-000|2
MP-00033236-010|1

#F>-- /u2/utssrc/family/CANNONBALL/testrel/CANNONBALL_shdyotan/build/bin/uti/show_fullconf
#F> [Th 14.06.2018 15:37:35]
#F>-----------------------------------------------------------------------------
#F> ERROR:
#F> File: /uts/u2/utssrc/family/CANNONBALL/testrel/CANNONBALL_shdyotan/build/data/fullconf,
#F> Parameter <SUB_FIELD> is defined
#F> but referenced shell variable or gparm <SELECTOR> is empty or does not exist
#F>-----------------------------------------------------------------------------

dmnux112_utssrc:1:testrel/CANNONBALL_shdyotan/custom> export SELECTOR=X
dmnux112_utssrc:0:testrel/CANNONBALL_shdyotan/custom> show_fullconf -v partno=MP-00033236-010

Values of /uts/u2/utssrc/family/CANNONBALL/testrel/CANNONBALL_shdyotan/build/data/fullconf that match the search criteria:
-===========================================================
type:      <virtual>
partno:    <MP-00033236-010>
name:      <MOBO>
contains:  < 1a03_1150 1a03_2000 1*_18_ 2*FRU_Chassis_Type 2*FRU_Chassis_Part_Number 2*FRU_Chassis_Serial 2*FRU_Board_Mfg_Date 2*FRU_Board_Mfg 2*FRU_Board_Serial 2*FRU_Board_Part_Number 2*FRU_Product_Manufacturer 2*FRU_Product_Part_Number 2*FRU_Product_Serial DMI_T0_AMI 1*_19_ 1*_20_ 1*_21_ BMC_0x18A1 PDB_HSC_0_IOUT PDB_HSC_0_PEAK_I PDB_HSC_1_IOUT PDB_HSC_1_PEAK_I BMC_Free_Memory NM_CUPS_CORE NM_CUPS_MEMORY CPU_0_DTS_TEMP CPU_1_DTS_TEMP CPU_0_PECI_TEMP CPU_1_PECI_TEMP CPU_0_MARGIN CPU_1_MARGIN SYS_FAN_0A SYS_FAN_0B SYS_FAN_1A SYS_FAN_1B SYS_FAN_2A SYS_FAN_2B SYS_FAN_3A SYS_FAN_3B SYS_FAN_4A SYS_FAN_4B SYS_FAN_5A SYS_FAN_5B SYS_FAN_6A SYS_FAN_6B SYS_FAN_7A SYS_FAN_7B SYS_FAN_8A SYS_FAN_8B SYS_FAN_9A SYS_FAN_9B SYS_FAN_10A SYS_FAN_10B CPU_0_DIMM_0_C_A CPU_0_DIMM_1_C_A CPU_0_DIMM_0_C_B CPU_0_DIMM_1_C_B CPU_0_DIMM_0_C_C CPU_0_DIMM_1_C_C CPU_0_DIMM_0_C_D CPU_0_DIMM_1_C_D CPU_0_DIMM_0_C_E CPU_0_DIMM_1_C_E CPU_0_DIMM_0_C_F CPU_0_DIMM_1_C_F CPU_1_DIMM_0_C_A CPU_1_DIMM_1_C_A CPU_1_DIMM_0_C_B CPU_1_DIMM_1_C_B CPU_1_DIMM_0_C_C CPU_1_DIMM_1_C_C CPU_1_DIMM_0_C_D CPU_1_DIMM_1_C_D CPU_1_DIMM_0_C_E CPU_1_DIMM_1_C_E CPU_1_DIMM_0_C_F CPU_1_DIMM_1_C_F PDB_HSC_0_TEMP PDB_HSC_1_TEMP PDB_TEMP SSD_0_TEMP SSD_1_TEMP SSD_2_TEMP SSD_3_TEMP SSD_4_TEMP SSD_5_TEMP SSD_6_TEMP SSD_7_TEMP PWR_UNIT_STATUS ACPI_POWER_STATE H20_LEAK SYS_CFM CFM_PER_WATT SYS_PCH_TEMP SYS_AMB_TEMP_0 SYS_AMB_TEMP_1 SYS_AMB_TEMP_2 SYS_AMB_TEMP_3 SYS_AMB_TEMP_4 AL5_0_0_TEMP AL5_0_1_TEMP AL5_1_0_TEMP AL5_1_1_TEMP AL5_2_0_TEMP AL5_2_1_TEMP AL5_3_0_TEMP AL5_3_1_TEMP AL5_4_0_TEMP AL5_5_0_TEMP AL5_6_0_TEMP AL5_7_0_TEMP SYS_VBAT SYS_VCORE_CPU_0 SYS_VCORE_CPU_1 CPU_0_PVCCIO CPU_1_PVCCIO BMC_CPU_Usage BMC_CPU_Util SYS_VMEM_0 SYS_VMEM_1 SYS_VMEM_2 SYS_VMEM_3 SYS_PCHAUX_STBY SYS_V1_15_AUX SYS_V1_2_AUX SYS_V1_8_AUX SYS_PCHAUX SYS_V3_3 SYS_V12 PDB_HSC_0_VIN PDB_HSC_0_VOUT PDB_HSC_0_PEAK_V PDB_HSC_1_VIN PDB_HSC_1_VOUT PDB_HSC_1_PEAK_V PDB_HSC_0_PIN PDB_HSC_0_PEAK_P PDB_HSC_1_PIN PDB_HSC_1_PEAK_P SYS_FAN_0_4_PIN SYS_FAN_5_10_PIN PUMP_PIN PCIE_RISER_0_PIN PCIE_RISER_1_PIN CPU0_VCCIO_VRHOT CPU1_VCCIO_VRHOT CPU0_VCCIN_VRHOT CPU1_VCCIN_VRHOT CPU0_VCCIO_TEMP CPU1_VCCIO_TEMP CPU0_VCCIN_TEMP CPU1_VCCIN_TEMP CPU0_PUMP_RPM_0 CPU0_PUMP_RPM_1 CPU1_PUMP_RPM_0 CPU1_PUMP_RPM_1 CPU0_PUMP_LQTEMP CPU1_PUMP_LQTEMP HSC_0_STATUS_H HSC_0_STATUS_L HSC_1_STATUS_H HSC_1_STATUS_L MAX_SSD_TEMP MAX_DIMM_TEMP H20_CABLE_BROKEN 2*NET_BMC NET_8086_a1af>
stext:     <Motherboard w/ TPM>
dtext:     <Motherboard w/ TPM>
count:     <0-1>
test_count: <0-1>
flags:     <test_menu no_fru>
test_tasks: <>
gparm:     <>
input_data: <SerialNumber:MSerialNumber BMC_MAC:MAC_BMC0 BMC_MAC1:MAC_BMC1>
input_text: <TEXT: MP-00033236-010>
valid:     <yes>
models:    <CANNONBALL>


dmnux112_utssrc:0:testrel/CANNONBALL_shdyotan/custom> export SELECTOR=BFT-MB
dmnux112_utssrc:0:testrel/CANNONBALL_shdyotan/custom> show_fullconf -v partno=MP-00033236-010

Values of /uts/u2/utssrc/family/CANNONBALL/testrel/CANNONBALL_shdyotan/build/data/fullconf that match the search criteria:
-===========================================================
type:      <virtual>
partno:    <MP-00033236-010>
name:      <MOBO>
contains:  < 1a03_1150 1a03_2000 1*_18_ 2*FRU_Chassis_Type 2*FRU_Chassis_Part_Number 2*FRU_Chassis_Serial 2*FRU_Board_Mfg_Date 2*FRU_Board_Mfg 2*FRU_Board_Serial 2*FRU_Board_Part_Number 2*FRU_Product_Manufacturer 2*FRU_Product_Part_Number 2*FRU_Product_Serial DMI_T0_AMI 1*_19_ 1*_20_ 1*_21_ BMC_0x18A1 PDB_HSC_0_IOUT PDB_HSC_0_PEAK_I PDB_HSC_1_IOUT PDB_HSC_1_PEAK_I BMC_Free_Memory NM_CUPS_CORE NM_CUPS_MEMORY CPU_0_DTS_TEMP CPU_1_DTS_TEMP CPU_0_PECI_TEMP CPU_1_PECI_TEMP CPU_0_MARGIN CPU_1_MARGIN SYS_FAN_0A SYS_FAN_0B SYS_FAN_1A SYS_FAN_1B SYS_FAN_2A SYS_FAN_2B SYS_FAN_3A SYS_FAN_3B SYS_FAN_4A SYS_FAN_4B SYS_FAN_5A SYS_FAN_5B SYS_FAN_6A SYS_FAN_6B SYS_FAN_7A SYS_FAN_7B SYS_FAN_8A SYS_FAN_8B SYS_FAN_9A SYS_FAN_9B SYS_FAN_10A SYS_FAN_10B CPU_0_DIMM_0_C_A CPU_0_DIMM_1_C_A CPU_0_DIMM_0_C_B CPU_0_DIMM_1_C_B CPU_0_DIMM_0_C_C CPU_0_DIMM_1_C_C CPU_0_DIMM_0_C_D CPU_0_DIMM_1_C_D CPU_0_DIMM_0_C_E CPU_0_DIMM_1_C_E CPU_0_DIMM_0_C_F CPU_0_DIMM_1_C_F CPU_1_DIMM_0_C_A CPU_1_DIMM_1_C_A CPU_1_DIMM_0_C_B CPU_1_DIMM_1_C_B CPU_1_DIMM_0_C_C CPU_1_DIMM_1_C_C CPU_1_DIMM_0_C_D CPU_1_DIMM_1_C_D CPU_1_DIMM_0_C_E CPU_1_DIMM_1_C_E CPU_1_DIMM_0_C_F CPU_1_DIMM_1_C_F PDB_HSC_0_TEMP PDB_HSC_1_TEMP PDB_TEMP SSD_0_TEMP SSD_1_TEMP SSD_2_TEMP SSD_3_TEMP SSD_4_TEMP SSD_5_TEMP SSD_6_TEMP SSD_7_TEMP PWR_UNIT_STATUS ACPI_POWER_STATE H20_LEAK SYS_CFM CFM_PER_WATT SYS_PCH_TEMP SYS_AMB_TEMP_0 SYS_AMB_TEMP_1 SYS_AMB_TEMP_2 SYS_AMB_TEMP_3 SYS_AMB_TEMP_4 AL5_0_0_TEMP AL5_0_1_TEMP AL5_1_0_TEMP AL5_1_1_TEMP AL5_2_0_TEMP AL5_2_1_TEMP AL5_3_0_TEMP AL5_3_1_TEMP AL5_4_0_TEMP AL5_5_0_TEMP AL5_6_0_TEMP AL5_7_0_TEMP SYS_VBAT SYS_VCORE_CPU_0 SYS_VCORE_CPU_1 CPU_0_PVCCIO CPU_1_PVCCIO BMC_CPU_Usage BMC_CPU_Util SYS_VMEM_0 SYS_VMEM_1 SYS_VMEM_2 SYS_VMEM_3 SYS_PCHAUX_STBY SYS_V1_15_AUX SYS_V1_2_AUX SYS_V1_8_AUX SYS_PCHAUX SYS_V3_3 SYS_V12 PDB_HSC_0_VIN PDB_HSC_0_VOUT PDB_HSC_0_PEAK_V PDB_HSC_1_VIN PDB_HSC_1_VOUT PDB_HSC_1_PEAK_V PDB_HSC_0_PIN PDB_HSC_0_PEAK_P PDB_HSC_1_PIN PDB_HSC_1_PEAK_P SYS_FAN_0_4_PIN SYS_FAN_5_10_PIN PUMP_PIN PCIE_RISER_0_PIN PCIE_RISER_1_PIN CPU0_VCCIO_VRHOT CPU1_VCCIO_VRHOT CPU0_VCCIN_VRHOT CPU1_VCCIN_VRHOT CPU0_VCCIO_TEMP CPU1_VCCIO_TEMP CPU0_VCCIN_TEMP CPU1_VCCIN_TEMP CPU0_PUMP_RPM_0 CPU0_PUMP_RPM_1 CPU1_PUMP_RPM_0 CPU1_PUMP_RPM_1 CPU0_PUMP_LQTEMP CPU1_PUMP_LQTEMP HSC_0_STATUS_H HSC_0_STATUS_L HSC_1_STATUS_H HSC_1_STATUS_L MAX_SSD_TEMP MAX_DIMM_TEMP H20_CABLE_BROKEN 2*NET_BMC NET_8086_a1af>
stext:     <Motherboard w/ TPM>
dtext:     <Motherboard w/ TPM>
count:     <0-1>
test_count: <0-1>
flags:     <test_menu is_fru cnt=usb*4 cnt_tst=usb*4>
test_tasks: <l_bios lc_bios l_smbios l_bmc  lc_bmc l_bmc_fru l_bpn_fru l_bmc_lan l_bmc_fan  l_mcu front_io fpanel_l drive_l uid_b power_b rear_io network_l power_l mb vga usb fan bmc_http reboot reboot_bmc reboot_soft reboot_hard    processor_m processor_l memory_m memory_s    l_nic lc_nic pxe_10g network_i network_p   l_drive lc_drive drive_r drive_bfp drive_bff      vmedia esxi system_s>
gparm:     <mobo_fru_pn="MP-00033236-010" dmi_version="0.81|2018/05/24" dmi_revision="0.81|2018/05/24" bios_fw_version="081" bmc_fw_revision="0.75|2017/10/20" pre_check_sensor_count="46">
input_data: <SerialNumber:MSerialNumber BMC_MAC:MAC_BMC0 BMC_MAC1:MAC_BMC1>
input_text: <TEXT: MP-00033236-010>
valid:     <yes>
models:    <CANNONBALL>

dmnux112_utssrc:0:testrel/CANNONBALL_shdyotan/custom>



1，xfind -L bmc_http | grep -v cful


debug psl
cd /u2/utsrrc/bin/sh
chomd +x CREATE_DUMMY_PSL

d cu ad
build.sh
./CREATE_DUMMY_PSL
./CREATE_DUMMY_PSL | grep "#F>"

the different between the test_tasks and 
test_tasks userconf.tst.gp
init_tasks userconf.gp



su - dcnmb15_01
MEN-BASH> CHECK_PSL
MEN-BASH> type CHECK_PSL
#if have we can copy from demo
cd /u2/utsrc/familly/DEMO/

su - dcnmb15_01
MEN-BASH> CHECK_PSL
MEN-BASH> type CHECK_FULL
vim summary.text

```