\# Enterprise Storage Administration Lab



\## Overview



This project demonstrates fundamental Linux storage administration concepts and hands-on implementation of enterprise storage management using Red Hat Enterprise Linux.



The lab covers filesystem management, mount points, UUID-based persistent mounting, Logical Volume Manager (LVM), storage monitoring, and storage expansion. The objective of this project is to simulate real-world storage administration tasks commonly performed by Linux System Administrators and Infrastructure Engineers.



This project was completed as part of my System Engineer learning roadmap.



\---



\## Technologies Used



\* Red Hat Enterprise Linux 9.5

\* Oracle VirtualBox

\* Linux Logical Volume Manager (LVM)

\* XFS Filesystem

\* Linux Storage Administration Tools

\* Bash Command Line



\---



\## Objectives



\* Understand enterprise storage design and architecture

\* Configure and manage storage using LVM

\* Create and manage filesystems

\* Configure persistent filesystem mounting using UUID and `/etc/fstab`

\* Implement separate storage areas for application and log data

\* Monitor filesystem utilization and storage growth

\* Perform online storage expansion without recreating partitions

\* Understand enterprise storage concepts including NAS, SAN, and RAID fundamentals



\---



\# Storage Architecture



The lab simulates an enterprise Linux storage environment:



```

Physical Disks

│

├── Disk 1 (5GB)

└── Disk 2 (5GB)



&#x20;       ↓



Physical Volumes (PV)



&#x20;       ↓



Volume Group (VG\_DATA)



&#x20;       ↓



Logical Volumes



├── LV\_APP

│   └── Mounted on /app

│

└── LV\_LOG

&#x20;   └── Mounted on /logdata



&#x20;       ↓



XFS Filesystem



&#x20;       ↓



Persistent Mounting using UUID and /etc/fstab

```



\---



\# Implementation



\## 1. Storage Provisioning



Configured additional virtual disks and prepared them for Linux storage management.



Tasks performed:



\* Disk detection and verification

\* Partition preparation

\* Physical Volume creation

\* Volume Group creation



\---



\## 2. Logical Volume Management (LVM)



Implemented storage allocation using LVM:



Created:



\* Volume Group:



&#x20; \* `VG\_DATA`



Logical Volumes:



\* `LV\_APP`



&#x20; \* Mounted to `/app`

&#x20; \* Used for application data



\* `LV\_LOG`



&#x20; \* Mounted to `/logdata`

&#x20; \* Used for log data



Benefits demonstrated:



\* Flexible storage allocation

\* Easier capacity management

\* Ability to expand storage without recreating partitions



\---



\## 3. Filesystem and Mount Management



Configured XFS filesystems and mounted them to their respective directories.



Implemented:



\* Filesystem creation

\* Mount point configuration

\* Storage verification



\---



\## 4. Persistent Mount Configuration



Configured automatic filesystem mounting after reboot using:



\* UUID identification

\* `/etc/fstab`



Validation performed using:



```bash

mount -a

```



and reboot testing to confirm persistent mounting.



\---



\## 5. Storage Expansion



Simulated application storage growth by increasing LV\_APP capacity.



Performed:



\* Logical Volume expansion using LVM

\* Filesystem expansion using XFS grow operation

\* Verification of increased filesystem capacity



This demonstrates real-world storage expansion workflow.



\---



\## 6. Storage Monitoring



Performed storage monitoring using Linux utilities:



Commands used:



```bash

df -h

df -Th

du -sh

lsblk

```



Monitoring focused on:



\* Filesystem utilization

\* Directory usage

\* Storage growth analysis

\* Capacity planning



\---



\# Enterprise Storage Concepts Learned



\## NAS (Network Attached Storage)



\* File-level storage

\* Commonly used for file sharing across networks



\## SAN (Storage Area Network)



\* Block-level storage

\* Provides storage devices over a network



\## RAID Fundamentals



Studied:



\* RAID 0

\* RAID 1

\* RAID 5

\* RAID 6

\* RAID 10



Concepts covered:



\* Striping

\* Mirroring

\* Parity

\* Redundancy



\---



\# Key Skills Demonstrated



\* Linux Administration

\* Storage Administration

\* Logical Volume Manager (LVM)

\* Filesystem Management

\* XFS Administration

\* Disk Management

\* Persistent Mount Configuration

\* Storage Monitoring

\* Troubleshooting

\* Capacity Planning



\---



\# Lessons Learned



Through this project, I gained hands-on experience with:



\* Understanding the Linux storage hierarchy:



\* Disk → PV → VG → LV → Filesystem → Mount Point



\* Difference between temporary mounting and persistent mounting



\* Importance of UUID and `/etc/fstab` in Linux systems



\* Difference between extending a Logical Volume and extending a filesystem



\* Practical storage troubleshooting and capacity management approaches



\* Enterprise storage concepts used in infrastructure environments



\---



\# Project Screenshots



\## Storage Architecture
![Storage Architecture](documentations/storage_architecture.png)


Shows the overall Linux storage hierarchy including disks, LVM layers, and mounted filesystems.



!\[Storage Architecture](screenshots/01\_storage\_architecture.png)





\---



\## Volume Group Configuration



Shows the configured LVM storage pool and available capacity.



!\[Volume Group](screenshots/02\_volume\_group.png)



\---



\## Logical Volumes



Shows the created logical volumes used for application and log storage.



!\[Logical Volumes](screenshots/03\_logical\_volumes.png)



\---



\## Persistent Mount Configuration



Shows UUID-based filesystem configuration using `/etc/fstab`.



!\[fstab Configuration](screenshots/04\_fstab\_configuration.png)



\---



\## Mounted Filesystems



Shows successful filesystem mounting after reboot verification.



!\[Mounted Filesystems](screenshots/05\_mounted\_filesystems.png)



\---



\## LVM Storage Expansion



Shows the process of extending logical volume capacity.



!\[LVM Expansion](screenshots/06\_lvm\_expansion.png)



\---



\## Storage Monitoring



Shows filesystem utilization and storage usage monitoring.



!\[Storage Monitoring](screenshots/07\_storage\_monitoring.png)

---

# Documentation

Additional technical documentation:

* [Storage Design](documentation/storage_design.md)

  * Initial storage planning and allocation strategy

* [Storage Architecture Diagram](documentation/storage_architecture.png)

  * Visual representation of disk, LVM, filesystem, and mount structure

* [Troubleshooting Notes](documentation/troubleshooting.md)

  * Problems encountered during implementation and resolution steps








