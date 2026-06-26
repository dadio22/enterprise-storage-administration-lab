\# Troubleshooting Notes



\## Issue 1 — fstab Mount Failure



\### Problem



After configuring `/etc/fstab`, running:



```bash

mount -a

```



returned an error:



```

mount: /app can't find UUID

mount: /logdata can't find UUID

```



\### Root Cause



The UUID entries inside `/etc/fstab` contained an incorrect character (`>`), causing Linux to search for a non-existing UUID.



\### Resolution



The incorrect character was removed from the UUID configuration.



The configuration was validated again using:



```bash

mount -a

```



The command completed successfully with no output, indicating the mount configuration was correct.



\---



\## Lesson Learned



\* Always validate `/etc/fstab` before rebooting

\* UUID provides persistent disk identification

\* Small configuration mistakes can prevent filesystem mounting

\* Testing changes before production deployment reduces risk



