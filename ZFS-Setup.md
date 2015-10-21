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

## Make sure to add to roll build anything that is not Yeti-specific


