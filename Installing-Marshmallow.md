_Marshmallow / LX13 has not been released yet_  

_Raw version, this is work in progress_  
If anything is unclear, check if the LX12.1 (Lollipop) installation guide provides more detail.  
If everything is unclear, don't install LX13 (Marshmallow). Wait a week or two until it has been tested by experienced users.  

## Download 
- LX13 ROM
- (System formatting tool - will be obsolete with the next build -> advanced menu)
- Mardon's LX13 GAPPS:  
  http://forum.xda-developers.com/android/apps-games/hdpi-google-apps-6-0-1-upd-20160121-t3307611

## Partition your SD card with exactly 1 partition
ALL DATA WILL BE LOST. Backup anything you need.  
Basically, you need a normal SD card; if you repartitioned for Lollipop, you must revert that.  
- Format to F2FS or ext4 (F2FS is the new standard), or
- if the partition is unformatted or FAT32, then it will automatically be formatted with F2FS later  
- use Partition Wizard (Win) or GParted (Linux)

## Flash LX13 kernel
- usual procedure (boot.img in the ROM.zip, fastboot)

## Wipe SD card
All data on the SD card will be deleted.

1. Boot to Recovery
1. Wipe data / Factory reset
1. Wipe media  

NOTE: this will format the card to F2FS if necessary, and create /data and /data/media on it.  
/data/media is used to emulate an SD card (Android acts like its content is on a separate SD card, where photos are stored for example). You cannot access /data/media via the plain file system with a card reader(?)

## Flash the images using sideload  
NOTE: You _must_ have the latest ADB version 1.0.32. Check with 'adb version'.  
With an older version you will get "protocol fault (no status)"  

1. reboot again to recovery
1. connect USB to PC
1. Select Apply update > Apply from ADB
1. (---will be obsolete in next build) On the PC, sideload the system formatting tool:  
    adb sideload System-Formatting-tool_signed.zip
1. Sideload LX13 rom (takes 10 minutes)
1. Sideload GAPPS (optional)
1. Sideload anything else you want (keyboard etc.)

NOTE: cm13 includes toybox instead of busybox (a tool to execute scripts). As a result, assume that images for older cm versions will not work.

NOTE: install GAPPS _before_ you boot for the first time. (Only before the first boot, installers get special privileges).

## Reboot
- the first boot will take a while
 
## Enjoy
- Instructions unclear, ca3%@//____
- this is 2016 and that little bugger runs cutting edge Android :)

## Random Notes
- In Recovery mode, initially any adb command other than sideload results in "unauthorized". Once you have booted and authorized the PC for adb access, Recovery can read the keys from /data.  
- It has initially been quite slow for me, but it improved a lot after an hour or so
- Speed is similar to Lollipop; except that Lollipop runs the CPU at 1.4GHz and Marshmallow at 1.0GHz. If you want more speed and less battery, use an app like 'No-frills CPU control' to run at 1.4GHz. Don't forget to check 'set at boot' or it will revert to 1.0 at next boot.
