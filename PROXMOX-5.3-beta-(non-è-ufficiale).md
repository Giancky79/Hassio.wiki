# Disable Commercial Repo
  >  sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

# Add PVE Community Repo
  >  echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

# Remove startup message
  >  sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

# Aggiungere e formattare disco con proxmox

### Partenza con un hdd vuoto (ad esempio sdb)

  > cfdisk /dev/sdb
  > new
  > write

### creare sdb1

  > vgcreate storage /dev/sdb1
  > (storage - nome qualsiasi)








  > sgdisk -N 1 /dev/sdb



### creare sdb1

  > pvcreate /dev/sdb1

  > pvscan 

  > vgcreate storage /dev/sdb1
  > (storage - nome qualsiasi)

### creare spazio
  
  > lvcreate storage --name extra /dev/sdb1 -L 100G (extra - nome qualsiasi, 100G - dimensione qualsiasi)

  > mkfs.ext4 /dev/storage/extra (ext4 - qualsiasi filesystem)  

***
* Filesystem	Description
* ext2	        High performance for fixed disk and removable media
* ext3	        Journaling version of ext2
* ext4	        Supports larger files and file system sizes
* vfat	        MS-DOS file system useful when sharing files between Windows and Linux
* XFS	        High-performance journaling file system
* Btrfs	        Addresses scalability requirements of large storage systems
***

  > lsblk -fs (controllo della scelta filesystem)

  > mkdir /mnt/iso

  > blkid

  > copiare UUID

  > nano /etc/fstab

  > UUID="inserire uuid" /mnt/iso ext4 defaults 0 2 (cambiare tipo formattazione)

  > mount -a (per montare senza avviare)

  > df -hk | grep (dir da verificare)

# creare partizione lvm thin-pool
 
  > lvcreate -L 498G -n extra storage 
  > (extra - nome qualsiasi, storage - dove crearla, 100G - dimensione qualsiasi)

  > lvconvert --type thin-pool storage/extra





  > lvextend -L +500M /dev/coco/chops

  > https://unixminx.wordpress.com/2014/09/25/how-to-create-lvm-using-pvcreate-vgcreate-lvcreate-and-lvextend-commands/


***
  vgextend storage /dev/sdx1

  lvextend -L +500M /dev/storage/extra
  (aggiungere spazio sotto-directory)

  vgdisplay

  lvdisplay

***


***
https://forum.proxmox.com/threads/create-an-additional-lvm-thin-disk.38733/

https://forum.level1techs.com/t/adding-a-second-hdd-to-proxmox/116019/4