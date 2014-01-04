wip - work in progress 

This page steps you through everything you need to install LegacyXperia (LX).

If you already know what you're doing, see [Installing LX in a Nutshell](Installing LX in a Nutshell)

This will take a while, 2-3 hours. 
You need basic skills with Windows XP/7 or Linux. 
Windows 8/8.1 cannot be used currently; the Sony drivers don't work.
OSX doesn't work, but you can run XP in a VM.


## Can you install LX on your phone?
Only if you have one of the following phones:
* Xperia Active – ST17i, ST17a [Satsuma]
* Xperia Arc – LT15i, LT15a [Anzu]
* Xperia Arc S – LT18i, LT18a [Ayame, but uses Anzu's files]
* Xperia Mini – ST15i, ST15a [Smultron]
* Xperia Mini Pro – SK17i, SK17a [Mango]
* Xperia Neo – MT15i, MT15a [Hallon]
* Xperia Neo V – MT11i, MT11a [Haida]
* Xperia Pro – MK16i, MK16a [Iyokan]
* Xperia Ray – ST18i, ST18a [Urushi]
* Live with Walkman – WT19i, WT19a [Coconut]

If your phone is not on the list, you can NOT install LX.
That goes for Xperia PLAY [Zeus] and Xperia Neo L [Phoenix], too. They are 2011 devices too, but different from the others.

Remember the [codename] for your phone !

## Choose your weapon
* LX 11.0 based on CM 11.0 based on AOSP 4.4 (KitKat)
* LX 10.2 based on CM 10.2 based on AOSP 4.3 (Jellybean)
* LX 10.1 based on CM 10.1 based on AOSP 4.2 (Jellybean)

Today (early January 2014), LX 11 has big new features and a lot of changes every day, but has some problems. LX 10.2 is better as a daily driver (DD) for most people. LX 10.1 may be slightly more reliable or faster than 10.2, for some people.
Mike uses 10.2 for his DD.

info: AOSP is the official Google Android ("Android Open Source Project"). CyanogenMod (CM) builds on top of that. LX builds on top of CM. 


## Unlock the bootloader
- remember the "fastboot button": if you have a physical menu button, that is the fastboot button; otherwise it is Volume-Up.
- follow the Sony unlock guide:  http://unlockbootloader.sonymobile.com/unlocking-boot-loader

info: during this guide, you install the Android SDK. This gives you the adb and fastboot tools, and the required drivers.


## Download the ROM
1. Go to the LX Project page: http://legacyxperia.github.io
1. Click on the Download link
1. Choose a version
1. Download the gapps file (this is google apps like the Play store. This is a lite version because the full gapps package does not fit on our phones. You can install missing apps like gmail later from the Play store. Every LX version needs its own gapps package).
1. Click on your phone's codename
1. Nightlies/Release doesn't really make sense today. Go to the newer one.
1. CHECK THE SIZE OF THE FILE! If the file is smaller then the older builds, the upload is not finished. Wait until the file size does not change before you download!


## (Follow the CyanogenMod installation guide)
1. Go here: http://wiki.cyanogenmod.org/w/Devices
1. Click "Show all devices"
1. Enter your codename in the search box
1. Click the link How to Install CyanogenMod on the Xperia [...]
1. Follow that guide, but use the LX rom instead of a CM rom

## First setup
- cm wizard
- brightness

## Advanced setup
- dev settings
- adb root
- location
- wifi
- usb