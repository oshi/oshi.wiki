This document is a placeholder demonstrate outputs from OSHI's SystemInfoTest class on various different operating systems. This is primarily as proof of functionality and correctness.

## Linux - Mint

### Hardware configuration

 - Virtual box, 8192MB ram, 1 cpu core, 24.7GB drive, 1 nic. AMD physical hardware

### uname -a output

````
uname -a
Linux config-VirtualBox 4.15.0-20-generic #21-Ubuntu SMP Tue Apr 24 06:16:15 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux
````

### Output

````
2019-06-08 17:22:48.733 [INFO] SystemInfoTest - Initializing System...
GNU/Linux Linux Mint 19.1 (Tessa) build 4.15.0-20-generic
manufacturer: innotek GmbH
model: VirtualBox (version: 1.2)
2019-06-08 17:22:48.963 [INFO] SystemInfoTest - Checking computer system...
serialnumber: 0
firmware:
  manufacturer: innotek GmbH
  name: unknown
  description: dmi:bvninnotekGmbH:bvrVirtualBox:bd12/01/2006:svninnotekGmbH:pnVirtualBox:pvr1.2:rvnOracleCorporation:rnVirtualBox:rvr1.2:cvnOracleCorporation:ct1:cvr:
  version: VirtualBox
  release date: 2006-12-01
baseboard:
  manufacturer: Oracle Corporation
  model: VirtualBox
  version: 1.2
  serialnumber: 0
2019-06-08 17:22:48.993 [INFO] SystemInfoTest - Checking Processor...
AMD FX(tm)-8350 Eight-Core Processor
 1 physical CPU package(s)
 1 physical CPU core(s)
 1 logical CPU(s)
Identifier: AuthenticAMD Family 21 Model 2 Stepping 0
ProcessorID: 0781FBFF01000520
2019-06-08 17:22:49.005 [INFO] SystemInfoTest - Checking Memory...
Memory: 5.8 GiB/7.8 GiB
Swap used: 0 bytes/1.1 GiB
2019-06-08 17:22:49.020 [INFO] SystemInfoTest - Checking CPU...
Uptime: 0 days, 00:17:47
Context Switches/Interrupts: 6320991 / 699007
CPU, IOWait, and IRQ ticks @ 0 sec:[555640, 5610, 62950, 336530, 75370, 0, 8000, 0]
CPU, IOWait, and IRQ ticks @ 1 sec:[555770, 5610, 62960, 337380, 75370, 0, 8000, 0]
User: 13.1% Nice: 0.0% System: 1.0% Idle: 85.9% IOwait: 0.0% IRQ: 0.0% SoftIRQ: 0.0% Steal: 0.0%
CPU load: 14.1% (counting ticks)
CPU load: 60.5% (OS MXBean)
CPU load averages: 2.52 2.37 1.55
CPU load per processor: 24.8%
Current Frequencies: 4.0 GHz
2019-06-08 17:22:50.173 [INFO] SystemInfoTest - Checking Processes...
Processes: 155, Threads: 496
   PID  %CPU %MEM       VSZ       RSS Name
  7157  59.5  9.2   4.1 GiB 731.3 MiB java
  7267  47.5  1.8   3.8 GiB 143.8 MiB java
  7290  44.8  0.9   3.8 GiB  68.6 MiB java
  1220  18.8  2.1   2.4 GiB 168.7 MiB cinnamon
  1512   4.4  3.2   1.9 GiB 252.9 MiB firefox
2019-06-08 17:22:50.598 [INFO] SystemInfoTest - Checking Sensors...
Sensors:
 CPU Temperature: 0.0°C
 Fan Speeds: []
 CPU Voltage: 0.0V
2019-06-08 17:22:50.602 [INFO] SystemInfoTest - Checking Power sources...
Power: Unknown
2019-06-08 17:22:50.603 [INFO] SystemInfoTest - Checking Disks...
Disks:
 /dev/sr0: (model: VBOX_CD-ROM - S/N: VB2-01700376) size: 1.1 GB, reads: ? (?), writes: ? (?), xfer: ? ms
 /dev/sda: (model: VBOX_HARDDISK - S/N: VB8b509dd6-95a33f45) size: 26.5 GB, reads: 45828 (888.0 MiB), writes: 15404 (1.9 GiB), xfer: 152400 ms
 |-- /dev/sda1: sda1 (ext4) Maj:Min=8:1, size: 26.5 GB @ /
2019-06-08 17:22:50.664 [INFO] SystemInfoTest - Checking File System...
File System:
 File Descriptors: 9088/808503
 / (Local Disk) [ext4] 14.8 GiB of 24.2 GiB free (61.2%), 1340451 of 1618848 files free (82.8%) is /dev/sda1  and is mounted at /
2019-06-08 17:22:50.690 [INFO] SystemInfoTest - Checking Network interfaces...
Network interfaces:
 Name: enp0s3 (enp0s3)
   MAC Address: 08:00:27:5b:7f:ef 
   MTU: 1500, Speed: 1.0 Gbps 
   IPv4: [10.0.2.15] 
   IPv6: [fe80:0:0:0:fd19:6172:4fb3:d52e] 
   Traffic: received 481456 packets/567.5 MiB (0 err); transmitted 94568 packets/6.7 MiB (0 err) 
2019-06-08 17:22:50.702 [INFO] SystemInfoTest - Checking Network parameterss...
Network parameters:
 Host name: config-VirtualBox
 Domain name: config-VirtualBox
 DNS servers: [127.0.0.53]
 IPv4 Gateway: 10.0.2.2
 IPv6 Gateway: 
2019-06-08 17:22:50.756 [INFO] SystemInfoTest - Checking Displays...
Displays:
2019-06-08 17:22:50.771 [INFO] SystemInfoTest - Checking USB Devices...
USB Devices:
 OHCI PCI host controller (Linux 4.15.0-20-generic ohci_hcd) [s/n: 0000:00:06.0]
 |-- USB Tablet (VirtualBox)
2019-06-08 17:22:50.779 [INFO] SystemInfoTest - Checking Sound Cards...
Sound Cards:
SoundCard@2a33fae0 [kernelVersion=Advanced Linux Sound Architecture Driver Version k4.15.0-20-generic., name=ICH - Intel 82801AA-ICH, codec=ac97]


````