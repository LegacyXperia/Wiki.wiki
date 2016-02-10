Raw version, this is work in progress.  
If anything is unclear, check if the 12.1 installation guide provides more detail.  
If everything is unclear, don't install LX13. Wait a week or two until it has been tested by experienced users.  

## Download 
- LX13 ROM
- (System formatting tool - will be obsolete with the next build -> advanced menu)
- Mardon's LX13 GAPPS:  
  http://forum.xda-developers.com/android/apps-games/hdpi-google-apps-6-0-1-upd-20160121-t3307611

## Partition your SD card with exactly 1 partition
ALL DATA WILL BE LOST. Backup anything you need.  
- Format to ext4 or F2FS
- or keep unformatted, then it will be formatted with F2FS later  
(tbd: I think fat32 gets reformatted to F2FS, too, but only 90% sure)
- use Partition Wizard (Win) or GParted (Linux)

## Flash LX13 kernel
- usual procedure (boot.img in the ROM.zip, fastboot)

## Wipe SD card
All data on the SD card will be deleted.  
1. Boot to Recovery
2. Wipe data / Factory reset
3. Wipe media  
Note: this will format the card to F2FS if necessary, and create /data and /data/media on it.
/data/media is used to emulate an SD card (Android acts like its content is on a seperate SD card, where photos are stored for example). You cannot access /data/media via the plain file system with a card reader(?)

## Flash the images using sideload  
NOTE: You _must_ have the latest ADB version 1.0.32. Check with 'adb version'.  
With an older version you will get "protocol fault (no status)"  

1. reboot again to recovery
2. connect USB to PC
3. Select Apply update > Apply from ADB
4. On the PC, sideload the system formatting tool:  
    adb sideload System-Formatting-tool_signed.zip
5. Sideload LX13 rom (takes 10 minutes)
6. Sideload GAPPS (optional)
7. Sideload anything else you want (keyboard etc.)

NOTE: cm13 includes toybox instead of busybox (a tool to execute scripts). As a result, assume that images for older cm versions will not work.

NOTE: install _all_ images before you boot for the first time. (Only before the first boot, the installers get special privileges).

## Reboot
- the first boot will take a while
 
## Enjoy
- Instructions unclear, ca3%@//____
- this is 2016 and that little bugger runs cutting edge Android :)

## Random Notes
- In Recovery mode, initially any adb command other than sideload results in "unauthorized". Once you have booted and authorized the PC, Recovery can read the keys from /data.  
