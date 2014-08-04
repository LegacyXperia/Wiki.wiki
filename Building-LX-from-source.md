#### Disclaimer

This guide merely puts all the relevant information for building CyanogenMod 11 from source for the Sony Ericsson Xperia 2011 line into one place.

The following is a compilation of the following guides:
- Mike's XDA thread: [\[GUIDE\]\[DEV\] How I build my own CM11.0 test build](http://forum.xda-developers.com/showthread.php?t=2543328)
- CynogenMod's build guide: [How To Build CyanogenMod Android for Sony Ericsson Xperia Mini ("smultron")](http://wiki.cyanogenmod.org/w/Build_for_smultron)

All credits go to their respective authors.

## What you'll need

- Modern computer (Linux, OS X, or Windows) w/a reasonable amount of RAM
- About ~35 GB of free storage.
- Decent Internet connection (you will be downloading a lot of data).
- Basic command line concepts such as ``cd`` for “change directory”, the concept of directory hierarchies, that in Linux they are separated by ``/``, etc. 

You will be building the ROM using Linux. You can either install a Linux distribution such as Ubuntu on your PC or set up a Virtual Machine (VM) on your Windows PC and have the VM run a Linux distribution. 

## Prepare the Build Environment

You only need to do these steps the first time you build. If you previously prepared your build environment and have downloaded the CyanogenMod source code for another device, skip to Prepare the device-specific code. 

### Install the Build Packages

Several "build packages" are needed to build CyanogenMod. You can install these using the package manager of your choice. A fast and common way to do this is by using the Linux Terminal and typing the ``apt-get install`` command.

The following packages are needed:
```
bison build-essential curl flex git gnupg gperf libesd0-dev libncurses5-dev
libsdl1.2-dev libwxgtk2.8-dev libxml2 libxml2-utils lzop openjdk-6-jdk
openjdk-6-jre phablet-tools pngcrush schedtool squashfs-tools xsltproc zip
zlib1g-dev g++-multilib gcc-multilib lib32ncurses5-dev lib32readline-gplv2-dev 
lib32z1-dev
```
An example to install a package would look like this:
```
sudo apt-get install lzop
```

The ``sudo`` upfront means that you are going to be running the command as "superuser" or admin.

### Create the directories
You will need to set up some directories in your build environment.

To create them type the following commands: 

```
mkdir -p ~/bin
mkdir -p ~/android/system
```
### Initialize the CyanogenMod source repository

Enter the following to initialize the repository:
```
cd ~/android/system/
repo init -u git://github.com/CyanogenMod/android.git -b cm-11.0
```
### Get the required local manifest

```
mkdir -p ~/android/system/.repo/local_manifests
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/semc.xml > ~/android/system/.repo/local_manifests/semc.xml
```
_Download the source code_
```
repo sync
```
_Download some commits from CyanogenMod gerrit which are not accepted yet_
```
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/updates.sh > ~/android/system/updates.sh
chmod a+x updates.sh
./updates.sh
```
_Get the prebuilts_
```
cd ~/android/system/vendor/cm
./get-prebuilts
```
_Setup the environment & prepare the device-specific code._

 If you wish to build for another device change the codename references from ``smultron`` to your codename of choice.
```
cd ~/android/system
. build/envsetup.sh
breakfast smultron
```
_Build the ROM (takes long time)_
```
brunch smultron
```
If the build finishes successfully, you will find the build here (change DATE into the date):
~/android/system/out/target/product/smultron/cm-11.0-DATE-UNOFFICIAL-smultron.zip

### The next times you want to build, you only need to do the following:

_Sync the repositories & make sure you are using the latest local_manifest._

```
cd ~/android/system/
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/semc.xml > ~/android/system/.repo/local_manifests/semc.xml
repo sync
```
_Download some commits from CyanogenMod gerrit which are not accepted yet_
```
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/updates.sh > ~/android/system/updates.sh
chmod a+x updates.sh
./updates.sh
```
_Setup the environment_
```
. build/envsetup.sh
```
_Build the ROM_
```
brunch smultron
```
If the build finishes successfully, you will find the build here (change DATE into the date):
~/android/system/out/target/product/smultron/cm-11.0-DATE-UNOFFICIAL-smultron.zip

### Steps to build only the kernel:

_Sync the repositories._
```
cd ~/android/system/
repo sync
```

_Setup the environment_
```
. build/envsetup.sh
```

_Build the kernel_
```
breakfast smultron
make -j4 bootimage
```

If the build finishes successfully, you will find the boot image here:
~/android/system/out/target/product/smultron/boot.img