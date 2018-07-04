## Table of Contents
1. [[ Introduction|Building-LX-from-source#1-introduction]]
1. [[ Prepare the Build Environment|Building-LX-from-source#2-prepare-the-build-environment]]
1. [[ Building LineageOS 11|Building-LX-from-source#3-building-lineageos-11]]
1. [[Building CyanogenMod 12.x|Building-LX-from-source#4-building-cyanogenmod-12]]
1. [[Building CyanogenMod 13.x|Building-LX-from-source#5-building-cyanogenmod-13]]
1. [[Building AOSP 5.x|Building-LX-from-source#5-building-aosp-5x]]
1. [[Help & Troubleshooting|Building-LX-from-source#6-help--troubleshooting]]


## 1. Introduction

The following guide is a compilation of the necessary steps needed to set up the build environment and compile CyanogenMod/LineageOS 11/12, AOSP 5.x for the Sony Ericsson Xperia 2011 Smartphone line. The first part of this guide will cover the needed steps to configure the build environment to compile CyanogenMod/LineageOS and/or AOSP. In a subsequent part the specific steps to compile either CyanogenMod/LineageOS 11, 12.x and/or AOSP 5.x will be covered.

> The following posts/guides were used:
- Mike's CM11 XDA thread: [\{All 2011\}\[GUIDE\]\[DEV\] How to build CyanogenMod 11.0 ](http://forum.xda-developers.com/showthread.php?t=2543328)
- Mike's CM12 XDA thread: [\{All 2011\}\[GUIDE\]\[DEV\] How to build CyanogenMod 12.0 ](http://forum.xda-developers.com/showthread.php?t=3041214)
- CyanogenMod's build guide: [How To Build CyanogenMod Android for Sony Ericsson Xperia Mini ("smultron")](http://wiki.cyanogenmod.org/w/Build_for_smultron)

> All credits go to their respective authors.

### What you'll need

- Modern computer (Linux, OS X, or Windows) w/a reasonable amount of RAM
- About ~40 GB of free storage. (For **one** device)
- Decent Internet connection (you will be downloading a **lot** of data).
- Basic command line concepts such as ``cd`` for “change directory”, the concept of directory hierarchies, which in Linux are separated by ``/``, etc. 

_You will be building the ROM using Linux. You can either install a Linux distribution such as Ubuntu on your PC or set up a Virtual Machine (VM) on your Windows PC and have the VM run a Linux distribution._

**NOTE:** I won't cover the necessary steps to set up a Linux environment, there are plenty of guides for this on the internet.

**NOTE 2:** I recommend installing the [Android SDK](https://developer.android.com/sdk/index.html) which includes many useful tools such as **adb** and **fastboot**.

## 2. Prepare the Build Environment

The following has to be done only once. If you already installed the build packages you are set to compile the Android/CyanogenMod/LineageOS version of your liking.

### Install the Build Packages

Several "build packages" are needed to build CyanogenMod/LineageOS. You can install these using the package manager of your choice. A fast and common way to do this is by using the Linux Terminal and typing the ``apt-get install`` command.

The following packages are needed:
```
bison build-essential curl flex git gnupg gperf libesd0-dev libncurses5-dev
libsdl1.2-dev libwxgtk2.8-dev maven libxml2 libxml2-utils lzop openjdk-7-jdk
openjdk-7-jre phablet-tools pngcrush schedtool squashfs-tools xsltproc zip
zlib1g-dev g++-multilib gcc-multilib lib32ncurses5-dev lib32readline-gplv2-dev 
lib32z1-dev lzma
```
For Ubuntu 15.10 (wily) and newer, substitute:

    lib32readline-gplv2-dev → lib32readline6-dev

For Ubuntu 16.04 (xenial) and newer, substitute (additionally see java notes below):

    libwxgtk2.8-dev → libwxgtk3.0-dev
    openjdk-7-jdk → openjdk-8-jdk

An example to install a package would look like this:
```
sudo apt-get install lzop
```

The ``sudo`` upfront means that you are going to be running the command as "superuser" or admin.

**NOTE:** If the _Java 1.7 packages_ ``openjdk-7-jdk``and ``openjdk-7-jre`` fail to download you will have to grab them from another software repository. This issue is quite common and you will find many posts about how to solve this on the internet. Just make sure you install OpenJDK 7 and not Sun Java 7. Tutorial on how to install openjdk on Ubuntu 16.04 included below.

**NOTE 2:** OpenJDK 7 is not officially supported when building CM11 but compiles it just fine. Officially OpenJDK 6 is needed for CyanogenMod/LineageOS 11. Consider installing it instead, if you plan to build CyanogenMod/LineageOS 11 only. It is also possible to have multiple Java versions installed and switch between them.

### Create the directories
You will need to set up some directories in your build environment.

To create them type the following commands: 

```
mkdir -p ~/bin
mkdir -p ~/android/system
```

**NOTE:** If you plan to build different versions of CyanogenMod/LineageOS/AOSP I'd suggest to make different folders for each, i.e ``~/android/cm-11/`` and ``~/android/aosp-lp/`` respectively. Remember to adjust the commands in this guide accordingly to reflect your folder configuration.

## 3. Building LineageOS 11

The following steps describe the needed steps to compile LineageOS 11 from source. You only need to do these steps the first time you build. If have already downloaded the sources and set up your environment continue [[here|Building-LX-from-source#the-next-times-you-want-to-build-you-only-need-to-do-the-following]].

### Initialize the LineageOS source repository

Enter the following to initialize the repository:
```
cd ~/android/system/
repo init -u git://github.com/LineageOS/android.git -b cm-11.0
```
### Get the required local manifest

```
mkdir -p ~/android/system/.repo/local_manifests
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/semc.xml > .repo/local_manifests/semc.xml
```
_Download the source code_
```
repo sync
```
_Setup the build environment_
```
. build/envsetup.sh
```
_Download some commits from LineageOS gerrit which are not accepted yet_
```
ln -s vendor/extra/updates.sh updates.sh
./updates.sh
```
_Get the prebuilts_
```
cd ~/android/system/vendor/cm
./get-prebuilts
```

### Build the ROM
_Setup the environment & prepare the device-specific code._

```
cd ~/android/system
. build/envsetup.sh
breakfast smultron
```
**NOTE:** If you wish to build for another device change the codename references from ``smultron`` to your codename of choice (i.e. ``breakfast anzu`` for the Xperia Arc/Arc S).

_Build the ROM (takes long time)_
```
brunch smultron
```
If the build finishes successfully, you will find the build here (with DATE being the current date):
``~/android/system/out/target/product/smultron/cm-11-DATE-UNOFFICIAL-LegacyXperia-smultron.zip``

### The next times you want to build, you only need to do the following

_Sync the repositories & make sure you are using the latest local_manifest._

```
cd ~/android/system/
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/semc.xml > .repo/local_manifests/semc.xml
repo sync
```
_Setup the environment_
```
. build/envsetup.sh
```
_Download some commits from LineageOS gerrit which are not accepted yet_
```
./updates.sh
```
_Build the ROM_
```
brunch smultron
```
If the build finishes successfully, you will find the build here (change DATE into the date):
``~/android/system/out/target/product/smultron/cm-11-DATE-UNOFFICIAL-LegacyXperia-smultron.zip``

### Steps to build only the kernel

_Sync the repositories._
```
cd ~/android/system/
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/semc.xml > .repo/local_manifests/semc.xml
repo sync
```
_Setup the environment_
```
. build/envsetup.sh
```
_Download some commits from LineageOS gerrit which are not accepted yet_
```
./updates.sh
```
_Build the kernel_
```
breakfast smultron
make -j4 bootimage
```

**NOTE:** ``-j4`` means you are going to use 4 threads on your CPU to build the kernel. Modern CPUs with i.e. 4 cores can run up to 8 threads.

If the build finishes successfully, you will find the boot image here:
``~/android/system/out/target/product/smultron/boot.img``

## 4. Building CyanogenMod 12

< coming soon >

## 5. Building CyanogenMod 13

< coming soon >

## 6. Building AOSP 5.x

< coming soon >

## 7. Help \& Troubleshooting

### Cherry-Pick failed

If you get a error like the following one while syncing
```
1  Applying change number 66213 ...
2  --> Subject: "libstagefright: Allow using camera recording buffer as input for encoder"
3  --> Project path: frameworks/av
4  --> Change number: 66213 (Patch Set 3)
5  --> Author: ZoliN <zltnngy@gmail.com> 2014-06-01 20:03:15
6  --> Committer: Michael Bestas <mikeioannina@gmail.com> 2014-09-10 22:04:53
7  From git://github.com/CyanogenMod/android_frameworks_av
8  * branch refs/changes/13/66213/3 -> FETCH_HEAD
9  error: 'cherry-pick' is not possible because you have unmerged files.
10  hint: Fix them up in the work tree,
11 hint: and then use 'git add/rm <file>' as
12 hint: appropriate to mark resolution and make a commit,
13 hint: or use 'git commit -a'.
14 fatal: cherry-pick failed
```
Check the path displayed in the ``Project path`` line (line 3) and delete that folder. In this case we want to delete the ``/android/system/frameworks/av`` folder.

### Package openjdk-7-jre has no installation candidate
and
### Package openjdk-7-jdk has no installation candidate
To fix this you need to:
```
1. Open your sources.list which is located in 
/etc/apt/sources.list
2. Add the following strings to the end of file
deb http://ppa.launchpad.net/openjdk-r/ppa/ubuntu xenial main
deb-src http://ppa.launchpad.net/openjdk-r/ppa/ubuntu xenial main
3. Save it. Now go to your terminal and type
sudo apt-get update
sudo apt-get install openjdk-7-jre openjdk-7-jdk -y
```