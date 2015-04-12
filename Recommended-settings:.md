**Recommended by our users**
* Governor: Intelliactive
* I/O Scheduler: Fiops or row
* TCP Congestion : Westwood
* GPU Governor : Simple Ondemand Or Msm-adreno-tz
* Hotplug : Intelliplug ( Keep screen off frequency to 787 MHz )
* Powersuspend : Hybrid
* Simple GPU Algorithm : On

**Recommended by our users**

Heres what I use and it gives me exceptionally good battery life and perfomance (may differ for others) /using faux-clock app


1.CPU Hotplug
* Intelliplug (I use fauxclock, so cant find the msm hotplug)
* Touch boost on
* Screen off frequency 787 mhz
* Hysterisis value : 8
* Profile : Ecoconservative
* Threshold value 350

2.Thermal Manager
* Intellithermal
* Frequency Throttle temp; 70
* Core throttle temp: 65

3.GPU manager
* Governor: msm-adreno-tz
* simple gpu algorithm
* gpu clock:320
* Simple governor (laziness); 5
* Ramp Threshold: 5

4. IO scheduler
* ROW (for both emmc and sd)
* Read ahead :1024
* Entropy: off

5.Memory Manager
* Zram: Off
* All the other options on
*  Swappines:80
* VFS cache pressure : 120
* Dirty ratio:20
* background ratio:5

6.Same page merge
* Intelli ksm enable
* Activation treshold :24
* Cycles per activation 3
* Pages to scan:400
* Scan delay interval :500

7.Battery Control
* Throttling - On
* Temperature threshold :45
* Throttle frequency:787

8.Miscellaneous
*  Powersuspend mode: Userspace
* powesuspend: On
* Dynamic file sync: on
* TCP congestion control:Westwood

Big thanks to **@metalrules321**