### Some Rules:
1. You **always** have to flash the kernel accompanying every build.
2. **Always** follow rule #1
3. **Don't** file bugs mentioning "Wifi is not working". Wifi is **always** tested and working before the release, except if I state that it's broken. If it's not working for you, you didn't follow rules #1 & #2.

### How to report issues to the bug tracker

If you have issues with the builds, you can report them in the bug tracker so we can look at them and possibly fix them. If you don't report something in the bug tracker and simply post it here in xda, we won't fix it for sure. There are hundreds of posts and it's not easy to keep track of them.

1. First check if there isn't a similar issue in the [[bug tracker|https://github.com/LegacyXperia/local_manifests/issues?state=open]]
1. Don't report issues if you are not using the kernel that was provided with the ROM.
1. Don't report issues for any other version than the latest test release.
1. Don't report issues if you haven't followed the *exact* order of installation steps.
1. Don't report issues if you have flashed any mod or use any script.
1. Don't report issues if you don't have the needed logs.

LegacyXperia is a work in progress. Looking at the wrong things cost precious time.

If you create a new issue, always include:
- Android version
- The release date
- A detailed description of the problem
- The device name
- Log files (not zipped and available to read live without downloading them)

Any issue that does not include the above info will be set to invalid and **closed without further notice**.


### How to get logs

#### Requirements:
* PC with adb installed or
* Market apps that collect the logs (see below) or
* Terminal emulator app or
* Legacy Xperia Center App

_Additionally to report battery problems_
* Install BetterBatteryStats (BBS) from [here](http://forum.xda-developers.com/showthread.php?t=1179809)

#### How To
* Android log: ``adb logcat -d`` or use an app like [[CatLog|https://play.google.com/store/apps/details?id=com.nolanlawson.logcat]]
* Last kernel log: ``adb shell su -c 'cat /proc/last_kmsg'`` (see also the remark below)
* Current kernel log: ``adb shell su -c 'dmesg'`` or use an app like [[dmesgLog|https://play.google.com/store/apps/details?id=t0mm13b.dmesglog]]
* Radio log: ``adb logcat -b radio`` 
* All-in-one solution, via opensource app, which support Kernel logs (dmsg), Last kernel log (last_kmsg)
  and Android log (Logcat) [SysLog app](https://play.google.com/store/apps/details?id=com.tortel.syslog)
* Battery usage: BetterBatteryStats: Menu > Dump to File
* Paste the logs on [[pastebin|http://pastebin.com/]] or a similar service, like [[gist|https://gist.github.com/]]. If the logs are provided as a zip file or can't be viewed live on the internet, the bug report will be closed as invalid.
* Create/update an issue on the [[bug tracker|https://github.com/LegacyXperia/local_manifests/issues?state=open]] and provide the link to the pasted log



If you had a kernel crash (reboot), try to capture the log in recovery before starting Android again: ``adb shell cat /proc/last_kmsg``  
If you have network issues, you need to provide the radio log along with the android log

If you want to get the logs on your device, open a terminal, type the ``su`` command and:

* Android log: ``logcat -d >/sdcard/logcat.txt``
* Last kernel log: ``cat /proc/last_kmsg >/sdcard/last_kmsg.txt``
* Current kernel log: ``dmesg >/sdcard/dmsg.txt``