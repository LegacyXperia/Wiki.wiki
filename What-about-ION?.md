#### What is Shared Memory?
Memory is usually private; an app takes a piece and nobody else can access it.  
Sometimes, it makes sense to share memory between processes; for example, an app writes to the screen buffer, while the gfx driver reads that same buffer to put it on the screen. You need a special memory system for that.

####PMEM vs. ION
Back with Gingerbread, every ARM chip maker (Qualcomm, TI, nVidia, Samsung, more?) had their own way of doing shared memory. The Qualcomm way was a system called **PMEM**.

Problem: when a vendor sells a chip to Sony and Samsung, he needs to write two drivers, one for each shared memory system.  
To reduce maintenance efforts, Google introduced **ION**, a unified shared memory system, that all vendors use since ICS 

Problem: from ICS forward, Qualcomm only provides graphics drivers for ION. PMEM is obsolete.  
For a while, stuff still worked, but it is getting worse for us - see the Google Maps app for example.


####Move to ION
An option is to rework the kernel, replace the PMEM system with ION, and replace the old PMEM drivers with newer ION drivers. A common problem on several old devices is, that the camera chip is non-standard, and Sony (Samsung, HTC) never wrote ION drivers for the old cameras. Moving to ION then means you lose the camera completely. 

A new solution is to move the kernel to ION, but have a PMEM system on top of ION so that the old camera libs can connect to it. As far as I know, this was pioneered by the Dev_Connection team that maintains the Samsung S+ i9001 (great team, hats off to Christopher83 especially).

Another implementation of an ION/PMEM hybrid was made by galaxyfreak for the HTC Explorer (Pico).

The i9001 and the Pico have similar hardware to our 2011 Xperias (msm7x30, 512MB RAM, similar specs).  
Feedback for the ION builds is very positive. Performance is good and it solves some graphics problems like the Google Maps flickering, and it solves the slow browser.

####ION on LegacyXperia
Well, it's a lot of work.  
On the i9001, 8 devs work on 1 device, while on our side, 1 dev works on 8 devices.  
The i9001 approach was to migrate 10.1 to ION, then 10.2, then 11; instead of directly doing 11-ION.  
I hope Mike can do that, it would be a big achievement and probably a big improvement; after the 3.x kernel, that would be the next big step forward.  
I also hope that maybe other experienced kernel hackers join in.
