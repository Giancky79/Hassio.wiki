## Disable Commercial Repo
* sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

## Add PVE Community Repo
* echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

## Remove startup message
* sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

## Aggiungere e formattare disco da terminale in proxmox:

fdisk -l

# trovate hdd da formattare

cfdisk /dev/sdx (x per partizione)

# selezionare per hdd nuovo

* New - Specify size in M-G-T (scegliere una lettera M(b),G(b),T(b))

* Type - Linux filesystem

* Write

* Quit

# attraverso il comando:

mkfs.ext4 /dev/sdx1 (x il vostro hdd da formattare, in questo caso ext4)

# differenze di Filesystem:

***
* Filesystem	Description
* ext2	        High performance for fixed disk and removable media
* ext3	        Journaling version of ext2
* ext4	        Supports larger files and file system sizes
* vfat	        MS-DOS file system useful when sharing files between Windows and Linux
* XFS	        High-performance journaling file system
* Btrfs	        Addresses scalability requirements of large storage systems
***

formattiamo con mkfs.ext4 -L nome /dev/sdx1

una volta creato, passiamo all'inserimento in proxmox

da terminale digitate 

pvcreate /dev/sdb1

vgcreate Data-Storage (va bene qualsiasi nome) /dev/sdb1

Inseriamo