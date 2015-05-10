This guide assumes you are familiar with flashing ROMs.
If you are new to this, also read the basics here: [Installing LegacyXperia for Dummies](Installing LegacyXperia for Dummies)

### Prepare SD Card
 - speed matters, this will hold the /data partition. UHS-1 / Class 10 strongly recommended.
   Note that Class10 cards can still differ a lot.
 - on Windows, use MiniTool partition wizard. On Linux, see *link*
 - partition 1: FAT32
 - partition 2: ext4 (4GB recommended, will hold all apps and data)
 - both partitions must be primary, and not active
 - you will not need tools like link2sd, int2ext. This ROM automatically mounts the 2nd partition as /data.
 
### Copy installer zips onto the SD card (FAT32 partition): 
 - AOSP ROM - see XDA thread  
   http://forum.xda-developers.com/showpost.php?p=59403141&postcount=1
 - System formatting tool
 - optional: F2FS data formatter
 - optional: GAPPS for 5.1.1
   http://forum.xda-developers.com/android/apps-games/hdpi-google-apps-5-1-t3066172
 - optional: supersu installer (AOSP does not included su)
   https://download.chainfire.eu/696/SuperSU/UPDATE-SuperSU-v2.46.zip?retrieve_file=1

### Flash all the files
 - extract boot.img from ROM and flash it using fastboot
 - boot phone into recovery
 - flash ("Apply update") the System formatting tool
 - optional: flash F2FS data formatter  
   Reports on F2FS vs. ext4 are mixed.  
   My own comparison showed little real-life difference while testing.  
   AndroBench said that read/write is similar, but SQL performance on F2FS is only 1/10 of ext4.
 - wipe data
 - wipe cache
 - Flash ROM
 - optional: flash GAPPS 5.1.1 (I would boot once without GAPPS to see if the base works)
 - optional: flash SU
 - Reboot


## Common Problems

- AOSP keyboard does not swype. Install the missing lib, or install Google keyboard.

- AOSP does not do MSC ("SDcard looks like USB stick to PC")

- AOSP is not Cyanogenmod. Wait for LX 12.1

- You see "optimizing 1 of 1..." on every boot.
Compiling an apk takes too long, you have to turn off the timeout temporarily.  
Add this line to /system/build.prop:  
dalvik.vm.dex2oat-flags=--no-watch-dog  
Thanks to bleuxeon  http://forum.xda-developers.com/showpost.php?p=60602549&postcount=299

- It is very slow. Maybe it is caused by the timeout problem above; maybe your SD card is too slow.  
  In my test, it is about as fast as KitKat (AOSP runs @1.4GHz, KitKat @1.0GHz, so basically Lollipop seems about 1/3 slower; this is a very unscientific back-of-the-envelope estimation).