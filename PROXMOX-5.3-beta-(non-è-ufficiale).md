# Disable Commercial Repo
* sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

# Add PVE Community Repo
* echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

# Remove startup message
* sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

# Aggiungere e formattare disco con proxmox: (provare metodo c)

1. ### 

apt policy parted

apt install parted

parted /dev/sdb mklabel gpt


2. ### cancellare partizioni

cfdisk /dev/sdx (x per partizione)

3. ### selezionare per hdd nuovo

***

* 

* Write

* Quit

***
sgdisk -N 1 /dev/sdb

pvcreate /dev/sdb1

pvscan 

vgcreate storage /dev/sdb1

lvcreate storage --name extra /dev/sdb1 -L 100G

mkfs.(scegliere tipo di filesystem)  /dev/storage/extra

***
* Filesystem	Description
* ext2	        High performance for fixed disk and removable media
* ext3	        Journaling version of ext2
* ext4	        Supports larger files and file system sizes
* vfat	        MS-DOS file system useful when sharing files between Windows and Linux
* XFS	        High-performance journaling file system
* Btrfs	        Addresses scalability requirements of large storage systems
***

lsblk -fs

mkdir /mnt/iso

blkid

UUID="inserire uuid" /mnt/iso xfs defaults 0 2

nano /etc/fstab

mount -a

df -hk | grep iso

lvextend -L +500M /dev/coco/chops

https://unixminx.wordpress.com/2014/09/25/how-to-create-lvm-using-pvcreate-vgcreate-lvcreate-and-lvextend-commands/

mkfs.xfs (o altri formati es. ext4) /dev/storage/extra

mkdir /iso

blkid

vi /etc/fstab

UUID="(mettere uuid dove creata dir)" /(nome dir) (formattazione) defaults (hdd) 0 2

mount -a

df -hk | grep (nome dir)

***
vgextend storage /dev/sdx1

lvextend -L +500M /dev/storage/extra
(aggiungere spazio sotto-directory)

e2label /dev/<disco-o-partizione> Debian
(aggiungere nome disco/partizione solo con estensione ext)

vgdisplay

lvdisplay

***

# creare partizione lvm-thin

lvcreate -L 498G(scegliere spazio) -n data pve

lvconvert --type thin-pool pve/data

***
