# Disable Commercial Repo
* sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

# Add PVE Community Repo
* echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

# Remove startup message
* sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

# Aggiungere e formattare disco con proxmox: (provare metodo c)

1. ### trovate hdd da formattare

fdisk -l

2. ### cancellare partizioni

cfdisk /dev/sdx (x per partizione)

3. ### selezionare per hdd nuovo

***

* New - Specify size in M-G-T (scegliere una lettera M(b),G(b),T(b))

* Type - Linux filesystem

* Write

* Quit

***
partprobe

### metodo a

cfdisk /dev/sdb

mkfs.ext4 /dev/sdb1

mkdir /backupvm

mount -t ext4 /dev/sdb1 /backupvm

pvcreate --metadatasize 250k -y -ff /dev/sdb1

vgcreate data /dev/sdb2

### metodo b

sgdisk -N 1 /dev/sdb

pvcreate --metadatasize 250k -y -ff /dev/sdb1

pvscan 

vgcreate vmdata /dev/sdb1

lvcreate roldy --name snookicoco /dev/sdb1 -L 200MB

mkfs.xfs /dev/roldy/snookicoco

mkdir /snookicoco

blkid

vi /etc/fstab

df -hk | grep snookicoco

lvextend -L +500M /dev/coco/chops

### metodo c <------- testare questo

https://unixminx.wordpress.com/2014/09/25/how-to-create-lvm-using-pvcreate-vgcreate-lvcreate-and-lvextend-commands/
***
provare gui

pvcreate /dev/sdx1

pvscan

vgcreate storage /dev/sdx1

partire da qui
***
lvcreate storage --name extra /dev/sdx1 -L 50G

mkfs.xfs (o altri formati es. ext4) /dev/storage/extra

mkdir /iso

blkid

vi /etc/fstab

UUID="(mettere uuid dove creata dir)" /(nome dir) (formattazione) defaults (hdd) 0 2

mount -a

df -hk | grep (nome dir)

***
vgextend storage /dev/sdx1
(aggiungere spazio, senza ricreare sdx1)

lvextend -L +500M /dev/storage/extra
(aggiungere spazio sotto-directory)

e2label /dev/<disco-o-partizione> Debian
(aggiungere nome disco/partizione solo con estensione ext)

***

# creare partizione lvm-thin

lvcreate -L 498G(scegliere spazio) -n data pve

lvconvert --type thin-pool pve/data

***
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

Inseriam