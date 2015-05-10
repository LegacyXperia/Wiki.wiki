This guide assumes you are familiar with flashing ROMs.
If you are new to this, also read the basics here: [Installing LegacyXperia for Dummies]

### Prepare SD Card
 - speed matters, this will hold the /data partition. UHS-1 / Class 10 strongly recommended.
   Note that Class10 cards can still differ a lot.
 - on Windows, use MiniTool partition wizard. On Linux, see *link*
 - partition 1: FAT32
 - partition 2: ext4 (4GB recommended, will hold all apps and data)
 - both partitions must be primary, and not active
 - you will not need tools like link2sd, int2ext. This ROM automatically mounts the 2nd partition as /data.
 
### Copy installer zips onto the SD card (FAT32 partition): 
 - AOSP ROM (see XDA thread)
 - System formatting tool
 - optional: F2FS data formatter
 - optional: GAPPS for 5.1.1
   http://forum.xda-developers.com/android/apps-games/hdpi-google-apps-5-1-t3066172
 - optional: supersu installer (AOSP does not included su)
   https://download.chainfire.eu/696/SuperSU/UPDATE-SuperSU-v2.46.zip?retrieve_file=1

### Extract boot.img from ROM and flash it using fastboot

### Flash all the files
 - boot phone into recovery
 - flash ("Apply update") the System formatting tool
 - optional: flash F2FS data formatter
   Reports on F2FS vs. ext4 are mixed. 
   My own comparison showed little real-life difference while testing. 
   AndroBench said that SQL performance on F2FS is 1/10 of ext4.
 - wipe cache
 - Flash ROM
 - optional flash GAPPS 5.1.1
 - optional flash SU
 - Reboot


## Common Problems

- AOSP keyboard does not swype. Install the missing lib, or install Google keyboard.

- You see "optimizing 1 of 1..." on every boot.
Compiling an apk takes too long, you have to turn off the timeout temporarily. 
add this line to /system/build.prop:  dalvik.vm.dex2oat-flags=--no-watch-dog
Thanks to bleuxeon  http://forum.xda-developers.com/showpost.php?p=60602549&postcount=299
