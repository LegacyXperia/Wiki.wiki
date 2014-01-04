WIP - Work In Progress 

This page steps you through everything you need to install LegacyXperia (LX).

If you already know what you're doing, see [Installing LX in a Nutshell](Installing LX in a Nutshell)

The first time, this will take a while, about 2-3 hours.  
Once you've done that, installing other Android versions is a lot easier.
 
You need basic skills with Windows XP/7 or Linux.  
Windows 8/8.1 cannot be used currently; the Sony drivers don't work.  
OSX doesn't work, but you can run XP in a VM.

## Before you Start: Checking the Basics

### Can you install LegacyXperia (LX) on your phone?
Only if you have one of the following phones:
* Xperia Active [Satsuma]
* Xperia Arc [Anzu]
* Xperia Arc S [Ayame, but uses Anzu's files]
* Xperia Mini [Smultron]
* Xperia Mini Pro [Mango]
* Xperia Neo [Hallon]
* Xperia Neo V [Haida]
* Xperia Pro [Iyokan]
* Xperia Ray [Urushi]
* Live with Walkman [Coconut]

If your phone is not on the list, you can NOT install LX.  
That goes for Xperia PLAY [Zeus] and Xperia Neo L [Phoenix], too. They are 2011 devices, but different from the others.

Remember the [codename] for your phone !

### Do you WANT to install LX?
If you value trouble-free reliability over everything else, better stay with stock Android.  
If you want the latest Android, more control over your phone, and you are willing to tinker with your phone and live with some bugs, try LX. You can always go back to stock if you don't like it.

### Do WE want you to install LX?
If you have some skills and help to make LX better, yes!  
If you're just a nice guy, have a brain and show a minimum of respect, yes.  
If you're a spoiled whiney person who thinks we all owe you something bcaus U SOO EMPORTENT: no.

### Outline: the Major Steps
1. Unlock the bootloader  
   (this gives you more boot options than "load Android", for example, boot to fastboot mode or recovery. This is like the Windows F8 boot menu)
2. Install the Android SDK on your PC  
   (this gives you the required drivers and tools to talk to your phone via USB, on a low level)
3. Install an LX kernel  
   (this is required for LX Android. It also provides a Recovery kernel, which lets you do low-level admin on the phone)
4. Install an LX Android ROM  
   (this is the actual Android system running on top of the Linux kernel. ROM basically means "Android system image")

> INFO What about Root?  
> Rooting makes you an administrator, so you can do anything you want.  
> The LX Rom is already rooted; you never need to root the phone yourself.


## Unlock the Bootloader, Install SDK
- remember the "fastboot button": if you have a physical menu button, that is the fastboot button; otherwise it is Volume-Up.
- follow the Sony unlock guide:  http://unlockbootloader.sonymobile.com/unlocking-boot-loader

> INFO  
> During the Sony guide, you install the Android SDK. This gives you the adb and fastboot tools, and (hopefully) installs the required adb and fastboot drivers.  
> Now you have low-level access to your phone, and you can also use the SDK to write Android apps. If you know Java, check the examples; it's quite easy to do a Hello World.


## Choose your weapon
* LX 11.0 based on CM 11.0 based on AOSP 4.4 (KitKat)
* LX 10.2 based on CM 10.2 based on AOSP 4.3 (Jellybean)
* LX 10.1 based on CM 10.1 based on AOSP 4.2 (Jellybean)

You can check the "Working/Not Working" lists on the LX project page: http://legacyxperia.github.io


LX 11 has big new features and a lot of changes every day, but still has some problems.  
LX 10.2 is better as a daily driver (DD) for most people.  
LX 10.1 may be slightly more reliable or faster than 10.2, for some people.  
If you're not sure, start with 10.2.

> INFO  
> AOSP is the official Google Android ("Android Open Source Project") that runs on Nexus phones. 
> CM (www.CyanogenMod.org) builds on top of AOSP, adds features and supports more phones. 
> LX builds on top of CM, to support the 2011 Xperias (CM support for our phones ends with v4.1).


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