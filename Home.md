Welcome to the RH236 wiki!

# ENV
## 1. Topology and Function
* KVM/storage cluster: `servera`-`serverd`
* KVM/disaster recovery: `servere`
* KVM/monitor(nagios): `manager`
* KVM/client: `workstation`
## 3. Disk
* servera-servere: `vda1`,`vda2` exists
* servera-serverb：`sda` exists

# EXAM
## 1 . Configure a Red Hat Storage cluster
> ### Config a Red Hat Storage trusted storage pool that contains the following nodes:
> * `servera`
> * `serverb`
> * `serverc`
> * `serverd`
>###  This trusted storage pool should use management encryption. You can find CA signed certificates for each one of your nodes at: ftp://workstation.lab.example.com/pub/
> ### The CA certificate is available at: `ftp://workstation.lab.example.com/pub/glusterfs.ca`


## 2. Configure storage bricks for `servera`
> ### Configure `servera` to provide the following storage bricks:
> * `/bricks/test/testvol_n1`
> * `/bricks/prod/prodvol_n1`
> ### Additionally,each brick should conform to the following requirements:
> * each brick should be `2GiB` in size
> * each brick should utilize an `appropriately` sized logical volume
> * each brick should be formatted as `xfs` with `512Byte` sized inodes


## 3. Configure storage bricks for `serverb`
> ### Configure `serverb` to provide the following storage bricks:
> * `/bricks/test/testvol_n2`
> * `/bricks/prod/prodvol_n2`
> ### Additionally,each brick should conform to the following requirements:
> * each brick should be `2GiB` in size
> * each brick should utilize an `appropriately` sized logical volume
> * each brick should be formatted as `xfs` with `512Byte` sized inodes


## 4. Configure storage bricks for `serverc`
> ### Configure `serverc` to provide the following storage bricks:
> * `/bricks/secure/secvol_n3`
> * `/bricks/prod/prodvol_n3`
> ### Additionally,each brick should conform to the following requirements:
> * each brick should be `2GiB` in size
> * each brick should utilize an `appropriately` sized logical volume
> * each brick should be formatted as `xfs` with `512Byte` sized inodes
> * the volume that uses this brick will need to support Red Hat Storage `snapshots`


## 5. Configure storage bricks for `serverd`
> ### Configure `serverd` to provide the following storage bricks:
> * `/bricks/secure/secvol_n4`
> * `/bricks/prod/prodvol_n4`
> ### Additionally, each brick should conform to the following requirements:
> * each brick should be `2GiB` in size
> * each brick should utilize an `appropriately` sized logical volume
> * each brick should be formatted as xfs with 512Byte sized inodes
> * the volume that uses this brick will need to support Red Hat Storage `snapshots`


## 6. Create a distributed volume
> ### Create a distributed volume on your Red Hat Storage cluster according to the following requirements:
> * the volumes uses the bricks `servera:/bricks/test/testvol_n1` and `serverb:/bricks/test/testvol_n2`
> * the volume is named `testvol`
> * the volume should allow `read/write` access to all systems in the `172.25.250.0/24` network
> * I/O encryption should be enabled for the volume for all systems in the `172.25.250.0/24` network


## 7. Create a replicated volume
> ### Create a replicated volume on your Red Hat Storage cluster according to the following requirements:
> * the volume uses the bricks `serverc:/bricks/secure/secvol_n3` and `serverd:/bricks/secure/secvol_n4`
> * the volumes is named `secvol`
> * the volume should allow `read/write` access to all systems in the `172.25.250.0/24` network
> * I/O encryption should be enabled for the volume for all systems in the `172.25.250.0/24` network


## 8. Create a distributed replicated volume
> ### Create a distributed replicated volume on your Red Hat Storage cluster according to the following requirements:
> ### the volume uses the bricks:
> * `servera:/bricks/prod/prodvol_n1`
> * `serverb:/bricks/prod/prodvol_n2`
> * `serverc:/bricks/prod/prodvol_n3`
> * `serverd:/bricks/prod/prodvol_n4`
> ### the volume is named `prodvol`
> ### the volume should allow `read/write` access to all systems in the `172.25.250.0/24` network
> ### I/O encryption should be enabled for the volume for all systems in the `172.25.250.0/24` network


## 9. Mount storage volumes on a client system
> ### Configure the system `workstation.lab.example.com` to mount your cluster volumes according to these requirements:
> * `testvol` should be mounted as an `gluster` native filesystem under `/test`
> * `secvol` should be mounted as an `NFS` filesystem under `/secure`
> * `prodvol` should be mount as an `glusterfs` native filesystem under `/production`
> * all mounts should persist across system `reboot`

## 10.Configure storage limits
> ### Configure storage limits on `workstation.lab.example.com` according to the following requirements:
> * Create the directory `/production/mp4`
> * Users on `workstation.lab.example.com` should have `read/write` permissons on `/production/mp4`
> * Users should not be able to use more than `128MiB` of space under `/production/mp4`


## 11. Configure a directory with access controls
> ### On the system client create a directory and secure it a according to the following requirements:
> * create the directory `/test/confidential`
> * `/test/confidential` should be owned by the user `root` and the group `hr`
> * the user `carmen` should have `read` and `write` access to `/test/confidential` and any other future directories or files created under this directory. however this user should not be able to access any other directoies or files which belong to the group `admins`
> * the user `julia` should have read access to `/test/confidential` and any other future directories or files created under this director. however this user should not be able to access any other directoies or files which belong to the group `admins`
> * all other users (current to future) should not be able to access `/test/confidential`


## 12. Configure asynchronous replication
> ### the volume `testvol` should be configured for asynchronous replication according to the following requirements:
> * content on `testvol` should be backed up to the volume `testcopy` on `servere`
> * the master node should be `servera`
> * testrep shoud be large enough to contain the entire contents of `testvol`
> * the replication must be use a non-privileged account,the account must be named `syncuser` and must belong to the group `syncgrp`
> * the master node should be limited to only being able to run the command necessary to perform replication


## 13. Create a snapshot
> ### create a snapshot for `secvol` on your Red Hat Storage cluster according to the following requirements:
> * the snapshot is named `safe-snap`


## 14. Create a tiered volume
> ### servera and serverb both have an iSCSI disk (/dev/sda) that is presumed to be faster than other disks on those systems.
> ### Use this device to create a tiered volume as follows:
> * The volume is named `tiervol`
> * The volume uses the following bricks (which you will need to create)
> * `servera:/bricks/tier/tiervol_n1` - this brick should reside on the iSCSI disk (/dev/sda)
> * `serverb:/bricks/tier/tiervol_n2` - this brick should reside on the iSCSI disk (/dev/sda)
> * `serverc:/bricks/tier/tiervol_n3` - this brick should reside on the primary disk (/dev/vda)
> * `serverd:/bricks/tier/tlervol_n4` - this brtck should reside on the primary disk (/dev/vda)
> ### Additionally, each brick should conform to the following requirements:
> * Each brick should be `2GiB` in size
> * Each brick should utilize an `appropriately` sized logical volume
> * Each brick should be formatted as `xfs` with `512Byte' sized.
> * `tiervol_n1` and `tiervol_n2` should be configured for `hot tiering`.
> * `tiervol_n3` and `tiervol_n4` should be configured for `cold tiering`. This should be a replicated volume as well.
> * The volume allows read/write access to all systems in the `172.25.250.0/255.255.255.0` network.


## 15. Configure monitoring
> ### Nagios has been preinstalled on monitor. Configure monitoring on this system as follows:
> * `manager` is able to monitor `servera`, `serverb`, `serverc`, `servere` and the trusted storage pool
> * The monitoring cluster name should be `ex236-gluster`
> * Nagios sends email notifications for glusterd to the `student` user on `manager`. 
> ### Note that this user has already been created for you on `workstation`, and the mail service has already been configured to listen for remote connections.