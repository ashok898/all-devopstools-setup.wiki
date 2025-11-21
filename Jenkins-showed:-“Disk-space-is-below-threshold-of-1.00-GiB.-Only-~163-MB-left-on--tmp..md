Welcome to the all-devopstools-setup wiki!
<img width="344" height="115" alt="image" src="https://github.com/user-attachments/assets/534ff11f-b82a-43e4-a477-c01cb80a614e" />
Your output confirms the root cause:

    Filesystem: /dev/mapper/rootvg-rootlv
    Type: xfs
    Size: 2.0G
    Used: 1.9G
    Available: 164M
    Mounted on: /

This means your **entire root filesystem is only 2 GB**, even though your Azure OS disk is **64 GB** (as shown in your previous screenshot). The rest of the disk space is unused because the root logical volume was never extended.

***

### ✅ Why Jenkins Still Shows the Error

*   Jenkins checks free space on `/tmp`, which is part of `/` (root).
*   Only **164 MB free** → below Jenkins threshold (1 GB).
*   Cleaning `/tmp` doesn’t help because the root partition itself is too small.

***

### ✅ Permanent Fix: Extend Root Filesystem to Use Full 64 GB

Since you are on RHEL with LVM (`/dev/mapper/rootvg-rootlv`), here’s the exact process:

***

#### **Step 1: Check Volume Group Free Space**

```bash
sudo vgdisplay
```

Look for `Free PE / Size`. If it shows \~62 GB free, you can extend the LV.

***

#### **Step 2: Extend Logical Volume**

```bash
sudo lvextend -l +100%FREE /dev/mapper/rootvg-rootlv
```

***

#### **Step 3: Grow XFS Filesystem**

```bash
sudo xfs_growfs /
```

***

#### **Step 4: Verify**

```bash
df -Th /
```

You should now see something like:

    Filesystem                Type  Size  Used Avail Use% Mounted on
    /dev/mapper/rootvg-rootlv xfs   64G   2G   62G   4% /

***

#### **Step 5: Restart Jenkins**

```bash
sudo systemctl restart jenkins
```

Then click **“Bring this node back online”** in Jenkins UI.

***

[root@rhel-vm opt]# sudo vgdisplay

  --- Volume group ---
  VG Name               rootvg
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  7
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                5
  Open LV               4
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <63.02 GiB
  PE Size               4.00 MiB
  Total PE              16133
  Alloc PE / Size       7168 / 28.00 GiB
  Free  PE / Size       8965 / <35.02 GiB
  VG UUID               oIvCcd-bn2k-q6Rg-m5Of-P1wS-ASkr-xtyoVv

[root@rhel-vm opt]#

[root@rhel-vm opt]# df -Th /tmp
Filesystem                Type  Size  Used Avail Use% Mounted on
/dev/mapper/rootvg-rootlv xfs   2.0G  1.9G  164M  92% /


[root@rhel-vm opt]# sudo xfs_growfs /dev/rootvg/tmplv

xfs_growfs: /dev/rootvg/tmplv is not a mounted XFS filesystem
[root@rhel-vm opt]# sudo xfs_growfs /tmp
xfs_growfs: /tmp is not a mounted XFS filesystem
[root@rhel-vm opt]# df -h /tmp
Filesystem                 Size  Used Avail Use% Mounted on
/dev/mapper/rootvg-rootlv  2.0G  1.9G  164M  92% /
[root@rhel-vm opt]# sudo lvextend -l +100%FREE /dev/mapper/rootvg-rootlv
  Size of logical volume rootvg/rootlv changed from 2.00 GiB (512 extents) to <37.02 GiB (9477 extents).
  Logical volume rootvg/rootlv successfully resized.

[root@rhel-vm opt]# sudo xfs_growfs /

meta-data=/dev/mapper/rootvg-rootlv isize=512    agcount=4, agsize=131072 blks
         =                       sectsz=4096  attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1
data     =                       bsize=4096   blocks=524288, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=2560, version=2
         =                       sectsz=4096  sunit=1 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 524288 to 9704448

[root@rhel-vm opt]# df -Th /
Filesystem                Type  Size  Used Avail Use% Mounted on
/dev/mapper/rootvg-rootlv xfs    38G  2.1G   35G   6% /

[root@rhel-vm opt]# sudo systemctl restart jenkins
[root@rhel-vm opt]# sudo systemctl enable jenkins
[root@rhel-vm opt]# sudo systemctl start jenkins
[root@rhel-vm opt]#

<img width="1762" height="643" alt="image" src="https://github.com/user-attachments/assets/2da7fa5f-9a5b-4cf4-baae-6fa84f84dbfa" />
