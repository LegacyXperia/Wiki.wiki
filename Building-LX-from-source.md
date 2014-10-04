## Introduction

The following guide is a compilation of the necessary steps needed to set up the build environment and compile CyanogenMod 11 for the Sony Ericsson Xperia 2011 Smartphone line.

> The following posts/guides were used:
- Mike's XDA thread: [\[GUIDE\]\[DEV\] How I build my own CM11.0 test build](http://forum.xda-developers.com/showthread.php?t=2543328)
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

## Prepare the Build Environment

You only need to do these steps the first time you build. If you previously prepared your build environment and have downloaded the CyanogenMod source code continue [[here|Building-LX-from-source#the-next-times-you-want-to-build-you-only-need-to-do-the-following]].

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

**NOTE:** If the _Java 1.6 packages_ ``openjdk-6-jdk``and ``openjdk-6-jre`` fail to download you will have to grab them from another software repository. This issue is quite common and you will find many posts about how to slove this on the internet. Just make sure you install OpenJDK 6 and not Sun Java 6.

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
~/android/system/out/target/product/smultron/cm-11-DATE-UNOFFICIAL-LegacyXperia-smultron.zip

### The next times you want to build, you only need to do the following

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
~/android/system/out/target/product/smultron/cm-11-DATE-UNOFFICIAL-LegacyXperia-smultron.zip

### Steps to build only the kernel

_Sync the repositories._
```
cd ~/android/system/
curl https://raw.githubusercontent.com/LegacyXperia/local_manifests/cm-11.0/semc.xml > ~/android/system/.repo/local_manifests/semc.xml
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

## Help \& Troubleshooting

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