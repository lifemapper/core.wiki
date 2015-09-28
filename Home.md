Welcome to the core wiki!


# Notes:
## Fresh Rocks Install:

Install the rolls:
* area51
* base 
* ganglia
* hpc
* java
* kernel
* os
* python
* sge (on LmCompute)
* webserver (on LmServer)
* zfs (on devel or beta)

## Update Python Roll

From Nadya: python roll in pc-167.calit2.optiputer.net in /root/roll/ with sqlite3.so
            Copy the iso and install it as usual (without rebuild of level server).  Then:

	rpm -el opt-python-27-2.7.9-1.x86_64
	rocks add roll python-6.2….iso clean=1
        rocks enable roll python
        (cd /export/rocks/install; rocks create distro)
        yum clean all
        rocks run roll python > add-roll-python.sh
        bash add-roll-python.sh > add-roll-python.out 2>&1


        
