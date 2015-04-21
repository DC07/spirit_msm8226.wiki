**Welcome to the Spirit.Kernel Changelog!**

Get [Spirit](http://forum.xda-developers.com/moto-g-2014/development/kernel-spirit-kernel-titan-t3056091) 

=========
r13
=========
* Compiled using GCC 5.0
* Patched to 3.4.107
* Increase battery level check interval
* writeback: increase bdi_min_ratio to 5
* block: cfq: merge tweaked tunables.
* Introduce new relation for freq selection
* Wait just 1 second for other CPU to halt
* net: combat buffer bloat

===========
r12
===========
* Patched 3.4.106 mainline kernel (thanks to Flashhh)
* Allow CPU-supported unaligned accesses
* Enable UNALIGNED_ACCESS
* enable ARCH_POWER
* lower swappiness
* vfp: remove double entries

==========
r11
==========
* Quick Wakeup
* Fix permission for power_efficient workqueue
* Optimize for non-rotational for deadline
* deadline: Allow 0ms deadline latency, increase the read speed
* Reverted Add sysinterface for GENTLE_FAIR_SLEEPERS [which caused system freeze]

===========
r10
==========
* FIx integer-overflow in veno,vegas
* psx2usb controller
* reclaim some more ram
* Built with Ofast flags
* Add sysinterface for GENTLE_FAIR_SLEEPERS
* Use Android device as USB keyboard/mouse [thanks neobuddy89 again]
* NOATIME and NODIRATIME as default
* workqueues tuning
* Introduce new relation for freq selection

===========
r9
===========

* Re-Added USB Force Fast charge [working great this time]
* Asynchronous Fsync: initial extraction of Async Fsync from HTC by faux
* Overclocking of slimbus by neobuddy89 and poondog
* PM: Introduce suspend state PM_SUSPEND_FREEZE
* Disable -fconserve-stack on ARM v2
* More Performance tweaks

===========
r8
===========
* Added DT2W,S2W and S2S drivers 
* Add pocketmode and deepsleep for dt2w
* Updated Powersuspend to 1.6

=========
r7
=========
* Add MSM Hotplug Driver | moar performance
* Sweep2Sweep driver *experimental*
* Removed Smartmax and PegasusQ governors
* Enable power efficient workqueues by default
* do not use msm_run_queue_stats
* enable/disable cpu-boost via sysfs
* softirq: reduce latencies
* Removed USB forced fast charge v2

===========
r6-exp
===========
* Remove Dynamic management of dirty page wirtebacks
* Removed lmk managemnet of non killable processes(resulted in bad performance)
* Sched optimizations
* Switched to UBER 4.9 toolchian
* CPU Underclocking 192Mhz Reported not working
* GPU OC 533Mhz | UC 100Mhz Reported not working
* RAM OC 566MHz Reported not working
* New 99LMK script by @Pizza_Dox
* Nvidia Patches to enhance power efficiency.

===========
r5
===========
* Intellithermal v2
* Dynamic management of dirty page writebacks (credits to @hurtsky)
* Dynamic management of timer slack
* LowMemoryKiller management of not killable processes
* increase Torch power 20mA

==========
r4
==========
* Compiled using UBER 4.7 toolchian | performance++
* Faux Sound Control 3.2
* KCAL v2 by @savoca
* Force SELinux permissive
* Optimized SLUB memory allocator
* USB forced fast charge v2
* Optimize Sfck Compression
* set sched_mc_power_savings to 2 (moar powarrrrrrr! saving)
* readahead to 256
* Stereo call recording support by skvalex

===========
r3
===========
* Added Simple GPU Algorithm
* Disable add_random
* Disable disable crc check for 30% extra performance in IO
* Dynamic FSync Control
* Updated Bfq
* Added FIFO iosched
* Optimized VFP Module
* Headset High Performance Mode
* Performance & Powersave Tweaks
* Much much more

=============
r2
=============
* Added New Governors: IntelliMM,INTELLIDEMAND,INTELLIACTIVE,SMARTMAX,PEG ASUSQ
* New iosched: BFQ/SIO/FIOPS/ZEN/VR IO Schedulers
* Advanced TCP Congestions: CUBIC(default)/HTCP/HSTCP/HYBLA/VEGAS/SCALABLE/LP/VENO/YEAH/ILLINOIS/WESTWOOD
* Kexec Hardboot patch for Multirom Support
* Added optimized ARM RWSEM algorithm.
* Graphite flags
* Reclaim RAM from loggers

============
r1
============
* Intelli_Plug by @faux123
* Powersuspend: new PM kernel driver for Android w/o early_suspend
* WQ_POWER_EFFICIENT
* Add /dev/frandom
* Added optimized ARM RWSEM algorithm.
* Add BFQ/SIO/FIOPS/ZEN/VR IO Schedulers
* Enable pipe flag.