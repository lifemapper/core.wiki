## Procedure on Yeti:
#### First build ZFS binary roll and install

     cd /opt/zfs/zfs-linux-roll-source/
     make binary-roll
     rocks add roll bfs-linux-*disk1.iso
     rocks enable roll zfs-linux
     (cd /export/rocks/install/; rocks create distro)
     rocks run roll zfs-linux > add-zfs.sh
     bash add-bfs.sh 2>&1 | tee add-bfs.out

#### Create ZFS pool from your disk

     zpool create -f tank /dev/sdb
     zpool list

#### Create volumes, slices, etc

     zfs create tank/lmcompute
     zfs set sharenfs=on tank/lmcompute   

#### Updated /etc/auto.master

     /share /etc/auto.share --timeout=1200
     /home  /etc/auto.home  --timeout=1200
     /data  /etc/auto.data  --timeout=1200

#### Added /etc/auto.data

     lmcompute yeti.local:/tank/lmcompute

#### Push /etc/auto.* to nodes and restart autofs
 
     rocks sync users
     service autofs restart
     rocks run host compute 'service autofs restart'

#### Failed! Edited /etc/exports file adding line (replaced line starting simply with /tank , no subdir)

     /tank/lmcompute 192.168.201.1(rw,async,no_root_squash) 192.168.201.0/255.255.255.0(rw,async)

#### Failed! Could this problem be related to large disk size??



## Make sure to add to roll build anything that is not Yeti-specific


