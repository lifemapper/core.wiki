# ZFS Setup on Yeti:
## First build ZFS binary roll and install:

* make sure ZFS roll has been installed

* build the binary roll

   * cd /opt/zfs/zfs-linux-roll-source/
   * make binary-roll
   * rocks add roll bfs-linux-*disk1.iso
   * rocks enable roll zfs-linux
   * (cd /export/rocks/install/; rocks create distro)
	rocks run roll zfs-linux > add-zfs.sh (examine it for errors, etc)
	bash add-bfs.sh 2>&1 | tee add-bfs.out  (examine output for errors)


* Create ZFS pool form your disk 
	zpool create -f tank /dev/sdb
	zpool list

* at this point you have the pool and can create volumes, slices, etc:
	zfs create tank/someslice
	zfs set sharenfs=on tank/someslice   

* and add mount point to /etc/auto.master /etc/auto.data similar to  what is done on badenov
