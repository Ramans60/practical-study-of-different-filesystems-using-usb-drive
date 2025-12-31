### Practical Study of USB File System Creation and Management in Linux

##Objective :

* This documentation presents a hands-on experiment using a USB drive in Linux to study multiple filesystems.
* Different filesystems such as FAT16, FAT32, exFAT, NTFS, EXT2, EXT3, and EXT4 are created and verified to observe filesystem behavior and disk usage.
> A 2 GB partition is specifically created for FAT16, due to its size limitation.
> Other filesystems are formatted on the USB drive as required for testing.

##System Overview :

* Operating System used: Linux
* Type of storage device: USB Drive
  
##Tools used:

* Command Line Interface (Terminal)
* Graphical User Interface (Disks Utility)

#Linux Terminal:

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 19-56-05" src="https://github.com/user-attachments/assets/481217b0-3295-4616-9190-b858b7706217" />

##Raw Disk :

* A raw disk is a storage device without any filesystem.
* It does not contain files and cannot be used until it is partitioned and formatted.

##Partitioning :

* Partitioning is the process of dividing a disk into logical parts.
* These are logical partitions, not physical ones.
* Each partition behaves like an independent disk.
* Partitioning is performed based on filesystem requirements, not a fixed rule for all filesystems.

##Why Filesystem Management Is Important ?

* Filesystem management ensures storage devices work correctly and safely.
* The chosen filesystem affects compatibility, storage limits, and reliability.
* Proper filesystem usage prevents data corruption.
* Filesystem knowledge is essential for system-level and storage-related work.

##Device Identification :

* Identify the USB drive by checking its size and device name.
*For this experiment, /dev/sdb is used.
*/dev/sda is not used, as it may affect internal system drives.

 Command Used :
```bash
  lsblk
```
<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-31-18" src="https://github.com/user-attachments/assets/88eef7e6-bc2a-489e-beac-ec5c35f6793a" />

##Unmounting the USB Device :
* The USB device must be unmounted before partitioning or formatting.
> Unmounting detaches the device from the operating system.
* This ensures the device is not actively in use during disk operations.
  
 Command Used :
```bash
  sudo umount /dev/sdb*
```
<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-23-35" src="https://github.com/user-attachments/assets/dd37a2bf-4e0e-4f1e-9a4c-1f34ec246b68" />

#Partitioning Strategy Used in This Experiment :

* FAT16 supports only small partition sizes.
* To test FAT16 correctly, a 2 GB partition is created on the USB drive.
> Other filesystems do not require this size restriction and can be tested separately.Partitioning Methods

#Partitioning is done using two methods:

1. Command Line Interface (Terminal Method)
2. Graphical User Interface (Disks Application)
The goal is to create a 2 GB partition for FAT16 testing.

##Method 1: Command Line Interface (Terminal Method)

Step 1: Open fdisk

 command used :
 ```bash
  sudo fdisk /dev/sdb
 ```

You will see:

 Command (m for help):
 
Step 2: Create a New Partition

Type n to create a new partition

Choose p for primary partition

Press Enter for partition number (default = 1)

Press Enter for first sector (default start)



Step 3: Specify Partition Size (IMPORTANT – FAT16)

fdisk will display:

Last sector, +/-sectors or +/-size{K,M,G,T,P} (...):

Type:

+2G

Press Enter.

This creates a 2 GB partition specifically for FAT16.

Step 4: Verify Partition

Type:

p

Expected output:

/dev/sdb1

Size

2G

Step 5: Save Changes

Type:

w

Press Enter.

Step 6: Confirm from Linux

lsblk

Expected output:sdb

└─sdb1

2G

<img width="1916" height="967" alt="Screenshot from 2025-12-30 17-40-43" src="https://github.com/user-attachments/assets/b8dd4353-41cc-4057-85bb-e663df11765a" />

##Method 2: GUI Method (Disks Application)

Step 1: Open Disks

Press Super (Windows key)

Type Disks

Open Disks


<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-41-53" src="https://github.com/user-attachments/assets/bc5ce3cd-549d-42de-84fe-ef9ba152ccaa" />

Step 2: Select USB Drive

* Ignore internal disk (large size)
  
* Select USB drive

Step 3: Unmount

* If mounted, click ⏏ Unmount

Step 4: Delete Existing Partition (If Required)

* Select existing partition
  
* Click – (minus) button
  
* Confirm deletion

Step 5: Create New Partition

* Click + (plus) button
  
* Choose size → 2 GB (for FAT16)
  
* Filesystem → choose later / none
  
* Click Create

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-42-33" src="https://github.com/user-attachments/assets/b0a5f8f9-20b5-4e29-b896-b11ad9956062" />

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-42-39" src="https://github.com/user-attachments/assets/ccb9c0b5-e938-41b8-809a-0d4d1127b3a5" />

Step 6: Verify

* Visually confirm one partition inside the USB drive.

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-42-57" src="https://github.com/user-attachments/assets/16487579-c496-4d07-b597-e35ca18095b9" />

##Filesystem Creation :

* Filesystems are created and tested based on their requirements.
  
* FAT16 is formatted on the 2 GB partition.
  
* Other filesystems are formatted as required for comparison.
  
* This document focuses only on formatting and verification.
  
* Filesystem Formatting and Verification

#FAT16 (2 GB Partition) :

Command used: 
```bash
sudo mkfs.vfat -F 16 /dev/sdb1 lsblk -f sudo umount /dev/sdb1
lsblk -f
sudo umount /dev/sdb
```

  

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-45-20" src="https://github.com/user-attachments/assets/ef495d9e-90c8-4e62-8002-b88b839381d7" />

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-50-11" src="https://github.com/user-attachments/assets/8c4c40c9-fbbc-4d1e-b4eb-f391cb8de0bf" />

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-50-34" src="https://github.com/user-attachments/assets/a527655b-a79e-4367-b3e0-4f16e6c70deb" />

* FAT16 is formatted on the 2 GB partition.
  
=> Do not require this size restriction

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-51-09" src="https://github.com/user-attachments/assets/b8d37d37-fe2b-4730-bb76-c0186797ec0f" />

* So delete the partition 

#FAT32 :

Command used:
```bash
 sudo mkfs.vfat -F 32 /dev/sdb1 lsblk -f sudo umount /dev/sdb
lsblk -f
sudo umount /dev/sdb
```


<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-52-14" src="https://github.com/user-attachments/assets/e165cff8-5f34-492f-82d0-56ab77b980e8" />

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-52-29" src="https://github.com/user-attachments/assets/fbd03817-b96e-44fb-92d6-002d834175c8" />

#EXT2 :

Command used:
```bash
sudo mkfs.ext2 /dev/sdb1 lsblk -f sudo umount /dev/sdb
lsblk -f
sudo umount /dev/sdb
```

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-57-05" src="https://github.com/user-attachments/assets/0e8c2600-224f-4de3-a525-3884d5d65add" />

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 17-58-03" src="https://github.com/user-attachments/assets/e4454b41-3ef9-4a56-a61d-fddac07ed2b7" />

#EXT3 :

 Command used:
```bash
sudo mkfs.ext3 /dev/sdb1 lsblk -f sudo umount /dev/sdb
lsblk -f
sudo umount /dev/sdb
```


<img width="1920" height="1080" alt="Screenshot from 2025-12-30 18-04-05" src="https://github.com/user-attachments/assets/6210d409-4015-41b5-81b6-b3086370ca90" />
<img width="1920" height="1080" alt="Screenshot from 2025-12-30 18-04-32" src="https://github.com/user-attachments/assets/94cfa205-0dc4-46c2-95b7-ae1023b7248b" />

#EXT4 :

Command used:
```bash
sudo mkfs.ext4 /dev/sdb1 lsblk -f sudo umount /dev/sdb
lsblk -f
sudo umount /dev/sdb
```
 
<img width="1920" height="1080" alt="Screenshot from 2025-12-30 18-05-30" src="https://github.com/user-attachments/assets/2013ddb4-832b-48fe-afa8-769771bf11f9" />

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 18-06-01" src="https://github.com/user-attachments/assets/1bc8a506-da0c-4613-a5a3-a46cb31c589a" />

#NTFS :

Command used:
```bash
sudo mkfs.ntfs -f /dev/sdb1 lsblk -f sudo umount /dev/sdb
lsblk -f
sudo umount /dev/sdb
```
 

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 18-10-25" src="https://github.com/user-attachments/assets/6100cfd4-acba-4451-afd5-ebe302fc03c2" />
<img width="1920" height="1080" alt="Screenshot from 2025-12-30 18-11-13" src="https://github.com/user-attachments/assets/8c4cc0b0-7959-4235-8483-0c8e532f4913" />

<img width="1920" height="1080" alt="Screenshot from 2025-12-30 18-11-32" src="https://github.com/user-attachments/assets/34160da2-e015-42de-91c9-89c69370c2b5" />



##File Systems Not Tested / Platform-Specific (Reference Only):

> This section lists filesystems that were not formatted or tested during this experiment.
> They are included only for awareness and completeness, not as part of practical execution.

1.exFAT :

  => Requires exfatprogs 
  
  command used :
  ```bash
     sudo mkfs.exfat /dev/sdb1 lsblk -f sudo umount /dev/sdb
  ```
2.APFS (Apple File System) :

 * Platform-specific filesystem used by Apple (macOS, iOS).
 * Not supported for formatting on standard Linux systems.
 * Linux does not provide a native mkfs utility for APFS.
 * Therefore, APFS was not tested in this experiment.
 
3.XFS :

 * High-performance Linux filesystem.
 * Commonly used in servers and large-scale storage systems.
 * Not ideal for small USB-based experiments.
 * Not tested, but listed for reference.
   
   ref command :
 ``` bash
      sudo mkfs.xfs /dev/sdb1
 ```
4.Btrfs :

* Modern Linux filesystem.
* Supports features such as snapshots, checksums, and compression.
* Requires specific tooling and use-case understanding.
* Not tested in this experiment.
  
  ref command :
  ```bash
   sudo mkfs.btrfs /dev/sdb1

  ```
5.F2FS (Flash-Friendly File System) : 
 
* Designed specifically for flash-based storage.
* Commonly used in Android devices, SSDs, and eMMC storage.
* Suitable for flash optimization scenarios.
* Not tested in this experiment.
  
 ref command :
  ```bash
   sudo mkfs.f2fs /dev/sdb1

  ```
6.FAT12 :

 * Legacy filesystem.
 * Historically used in very small storage media such as floppy disks.
 * Rarely used in modern systems.
 * Not tested, included only for completeness.
   
  ref command :
  ```bash
   sudo mkfs.vfat -F 12 /dev/sdb1
  ```
#Important Note :

 * The above filesystems are not part of the practical formatting steps.
 * Commands are shown only as reference, not executed.
 * Practical testing in this document is limited to the filesystems described in the Filesystem Formatting section.

##Mounting :

* Mounting attaches the filesystem to the operating system.
* Allows access to files and directories after formatting.
  
command used :
```bash
   udisksctl mount -b /dev/sdb1
```
##Verification :

* Verify filesystem type, size, and mount status.
  
command used :
  ```bash
     lsblk -f
  ```
##Attachments : 

1.Terminal screenshots
2.GUI screenshots
3.Output verification screenshots

##Final Note :

* Partitioning depends on filesystem requirements
* 2 GB partition was created specifically for FAT16
* Other filesystems were tested based on their compatibility
