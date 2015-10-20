# ZFS Setup on Yeti:
## First build ZFS binary roll and install:

* make sure ZFS roll has been installed

* build the binary roll  ::

    cd /opt/zfs/zfs-linux-roll-source/
    make binary-roll
    rocks add roll bfs-linux-*disk1.iso
    rocks enable roll zfs-linux
    (cd /export/rocks/install/; rocks create distro)
    rocks run roll zfs-linux > add-zfs.sh (examine it for errors, etc)
    bash add-bfs.sh 2>&1 | tee add-bfs.out  (examine output for errors)

* Create ZFS pool form your disk  ::

    zpool create -f tank /dev/sdb
    zpool list

* at this point you have the pool and can create volumes, slices, etc  ::

    zfs create tank/lmcompute
    zfs set sharenfs=on tank/lmcompute   

* and add new tank mapping to /etc/auto.master   ::

    /share /etc/auto.share --timeout=1200
    /home  /etc/auto.home  --timeout=1200
    /tank  /etc/auto.tank  --timeout=1200

* and add new file, /etc/auto.tank.  This creates /tank/lmcompute directories mapped to /tank/lmcompute/* on frontend.   ::

    lmcompute badenov.local:/tank/lmcompute/&




\
, then mount  /etc/auto.data similar to  what is done on badenov
