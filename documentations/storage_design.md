\## Proposed Layout



OS:

/ = 50GB



Application Data:

/app = 100GB



Log Storage:

/logdata = 100GB



\## Reasoning



The root filesystem is allocated 50GB because Linux operating systems generally do not require large amounts of storage. Application data is allocated 100GB to allow room for application growth and future expansion. Log storage is separated into its own filesystem with 100GB to prevent excessive log growth from impacting the operating system or application storage.



\---



\## Implemented Lab Configuration



Due to local virtual machine resource limitations, the lab implementation used a smaller storage layout while maintaining the same enterprise storage design principles.



Implemented Layout:



Operating System:

/

\- RHEL system filesystem



Application Storage:

LV\_APP

\- Mounted on /app

\- XFS filesystem



Log Storage:

LV\_LOG

\- Mounted on /logdata

\- XFS filesystem



Storage Management:



Disk

↓

Physical Volume (PV)

↓

Volume Group (VG\_DATA)

↓

Logical Volume (LV\_APP, LV\_LOG)

↓

Filesystem

↓

Mount Point



The implementation demonstrates flexible storage allocation using LVM and allows future capacity expansion without recreating partitions.

