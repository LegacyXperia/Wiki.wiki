How to install LX 12.1 (based on CM).
It also works for AOSP 5.1.1 which is no longer maintained.  

This guide assumes you are familiar with flashing ROMs.
If you are new to this, also read the basics here: [Installing LegacyXperia for Dummies](Installing LegacyXperia for Dummies)

### Step 1: Prepare SD Card
 - speed matters, this will hold the /data partition. UHS-1 / Class 10 strongly recommended.
   Note that Class10 cards can still differ a lot; the orange Samsung EVO cards seem to be good for this use case.
 - on Windows, use MiniTool partition wizard and an SD card reader (easy). On Linux, use gparted, or see [[Partitioning the SD Card using ADB|Partitioning the SD Card using ADB]] (not easy)
 - partition 1: FAT32
 - partition 2: ext4 (at least 4GB recommended, this will hold all apps and data)
 - both partitions must be primary, and not active
 - you will not need tools like link2sd, int2ext. This ROM automatically mounts partition 2 as /data.
 
### Step 2: Copy installer zips onto the SD card (FAT32 partition): 
 - LX12: https://s.basketbuild.com/devs/LegacyXperia  
   (or LX AOSP: http://forum.xda-developers.com/showpost.php?p=59403141&postcount=1 )
 - System formatting tool  
   download from subfolder /misc
 - optional: F2FS data formatter (same folder as formatting tool)
 - optional: GAPPS matching the Android version, e.g. Mardon's build for 12.1 (5.1.1)
   http://forum.xda-developers.com/android/apps-games/hdpi-google-apps-5-1-t3066172
   (you can run LX without GAPPS, but then you don't have access to the Google app store)
 - optional, only for AOSP: supersu installer (AOSP does not include su)  
   https://download.chainfire.eu/696/SuperSU/UPDATE-SuperSU-v2.46.zip?retrieve_file=1

### Step 3: Flash all the files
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
 - optional: flash GAPPS 5.1.1  
   I always boot once without GAPPS to see if the base ROM works well.  
   Note: GMSCore.apk (currently app 10/12) is very big, and ART compilation takes ±7 minutes.  
   On AOSP, this can triggers the 6 minute timeout, and can cause a loop that kills performance. The current workaround is to disable the timeout ("--no-watchdog").
 - optional: flash SU (only needed for AOSP)
 - Reboot


## Common Problems in Lollipop

- AOSP keyboard does not swype. Install the missing lib, or install Google keyboard.

- AOSP does not do MSC ("SDcard looks like USB stick to PC")

- You see "optimizing 1 of 1..." on every boot.
This is usually GMSCore.apk from the GAPPS package, or Facebook; it could be any very large app.  
Compiling an apk takes too long (>6 minutes), you have to turn off the timeout temporarily.  
Add this line to /system/build.prop:  
dalvik.vm.dex2oat-flags=--no-watch-dog  
Thanks to bleuxeon  http://forum.xda-developers.com/showpost.php?p=60602549&postcount=299  
(Hint: my preferred way to do it is with ES File Explorer. Otherwise, I do adb pull/push via USB. Or search for "tomi build prop editor")
Note that this is already done for LX 12.1

- Everything is very slow. Maybe it is caused by the timeout problem above; maybe your SD card is too slow.  
Set Settings > Developer Options > Show CPU usage to see if anything hogs the CPU.  
In my test with two Rays side by side, LX 5.1.1 is similar to LX11 (LX5.1.1 runs @1.4GHz and LX11 @1.0GHz, so basically LX5.1.1 seems about 1/3 slower; this is a very unscientific back-of-the-envelope estimation).

## Choose a fast SD-Card
Many SD cards have fast sequential speed (20..90MB/s) but only slow random access performance. But for Android Apps running smoothly, random read / write performance with blocksize 4k is most important. You can check this on Windows with CrystalDiskMark (4k, QD=1) and on Linux with fio. Fio is also included with CM12.1 (/system/xbin/fio). For fio, use parameter sets fsync=1,size=32m,rw=randwrite and fsync=1,size=128m,rw=randread.

Some benchmark results:

    Xperia Pro internal eMMC flash random 4k read,  yaffs2: 4876KB/s
    Xperia Pro internal eMMC flash random 4k write, yaffs2: 1987KB/s

    Sandisk Ultra 32GB UHC-1 random 4k read,  fat32: 3746KB/s
    Sandisk Ultra 32GB UHC-1 random 4k read,  ext4 : 2594KB/s
    Sandisk Ultra 32GB UHC-1 random 4k write, fat32: 2095KB/s
    Sandisk Ultra 32GB UHC-1 random 4k read,  ext4 :  220KB/s

    Samsung Evo+  32GB UHC-1 random 4k read,  fat32: 7450KB/s
    Samsung Evo+  32GB UHC-1 random 4k read,  ext4 : 7400KB/s
    Samsung Evo+  32GB UHC-1 random 4k write, fat32: 4300KB/s
    Samsung Evo+  32GB UHC-1 random 4k read,  ext4 : 1000KB/s


In general, random write is slower on ext4 than on fat32 due to journaling and meta data.


You can check if your sdcard speed is a bottle neck as follows:
* run adb shell via USB
* invoke vmstat command and look at [wa] column

If [wa] is high during app usage / app start / whatever, your phone most probably is busy with sd card access.

If [us] or [sy] is high, your CPU is busy.

All of these value range from 0 to 100 while 100 meaning 100% load.


Also, when partitioning the SD card, proper partitition alignment is crucial. This involves making start sectors of all partitions divisible by erasure block size and adding stride / striping parameters on ext4 creation. Here you'll find some tutorials on this topic:
* https://wiki.gentoo.org/wiki/SDCard
* https://blogofterje.wordpress.com/2012/01/14/optimizing-fs-on-sd-card/
* https://wiki.ubuntuusers.de/Installation_auf_Flashmedien

For a particular Samsung Evo+ 32GB UHC-1 card, erasure block size turned out to be 16MiB, i.e. ``stripe-width=2048``. The following partition layout turned out to be optimal:

    Disk /dev/sdi: 29.8 GiB, 32010928128 bytes, 62521344 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x00000000

    Device     Boot    Start      End  Sectors  Size Id Type
    /dev/sdi1           8192 54132734 54099967 25.8G  c W95 FAT32 (LBA)
    /dev/sdi2       54132735 62521343  8388609    4G 83 Linux

According to the rule, start sector for partition 1 should have been 32768, but this resulted in slower fat32 random 4k write performance (3773KB/s instead of 4300KB/s).