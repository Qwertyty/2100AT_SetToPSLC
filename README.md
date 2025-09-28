##### ./msecli-arm -N -l -n /dev/nvme0

```
Device Name            : /dev/nvme0
Namespace Count        : 1
Total Space            : 1024209543168 bytes
Available Space        : 0 bytes
Largest Media Fragment : 1024209543168 bytes

Namespace ID           : 1
Namespace EUI          : 0x00A0750141454535
OS Device              : /dev/nvme0n1
Total Size             : 1024209543168 bytes
Max Capacity           : 1024209543168 bytes
Total Allocated        : 1024209543168 bytes
LBA Data Size          : 512 bytes
Metadata Size          : 0 bytes

Supported LBA Format List:
Index    -    LBA Format
-----         ----------
    0    -    LBA Data Size: 512,  MetaData Size: 0,  Relative Performance: Best

Device Name  : /dev/nvme0
Successfully listed namespace details
CMD_STATUS   : Success
STATUS_CODE  : 0
TIME_STAMP   : Sat May  7 11:23:02 2022

Copyright (C) 2024 Micron Technology, Inc.
```





##### ./msecli-arm -M -b 100 -n /dev/nvme0

```
Device Name  : /dev/nvme0

Failed to create SLC physical capacity!

CMD_STATUS   : Physical configuration of the SSD is in temporary locked state. Please delete all existing namespace and try again.
STATUS_CODE  : 65
TIME_STAMP   : Sat May  7 11:23:52 2022

Copyright (C) 2024 Micron Technology, Inc.
```



##### ./msecli-arm -N -d 1 -n /dev/nvme0

```
Deleting namespace 1 (EUI 0x00A0750141454535) will erase all of the data
stored on that namespace.
Are you sure you want to continue(Y|N):y
Deleting namespace will take a while to complete
.
Device Name  : /dev/nvme0
Successfully deleted namespace. Please reboot or restart driver.
CMD_STATUS   : Success
STATUS_CODE  : 0
TIME_STAMP   : Sat May  7 11:38:08 2022

Copyright (C) 2024 Micron Technology, Inc.
```



##### nvme reset /dev/nvme0

```
[   34.517788] nvme nvme0: resetting controller
[   34.595384] nvme nvme0: 4/0/0 default/read/poll queues
```



##### ./msecli-arm -M -b 100 -n /dev/nvme0

```
Device Name  : /dev/nvme0

Successfully created SLC physical capacity!

CMD_STATUS   : Success
STATUS_CODE  : 0
TIME_STAMP   : Thu Jan  1 00:01:42 1970
```





##### ./msecli-arm -N -c -y -n /dev/nvme0

```
Device Name  : /dev/nvme0
Successfully created namespace. Please reboot or restart driver for new namespace to become available.
CMD_STATUS   : Success
STATUS_CODE  : 0
TIME_STAMP   : Sat May  7 12:10:48 2022

Copyright (C) 2024 Micron Technology, Inc.
```

