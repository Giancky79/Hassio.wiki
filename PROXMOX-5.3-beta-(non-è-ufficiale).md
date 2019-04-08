# Disable Commercial Repo
  > sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

# Add PVE Community Repo
  > echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

# Remove startup message
  > sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

# Aggiungere e formattare disco con proxmox

### Partenza con un hdd vuoto (ad esempio sdb)

  > cfdisk /dev/sdb
  
  > new
 
  > write

  > mkfs.ext4/xfs -L storage /dev/sdb1

  > lsblk -fs (controllo della scelta filesystem)

  > mkdir /mnt/iso

  > blkid

  > copiare UUID

  > nano /etc/fstab

  > UUID="inserire uuid" /mnt/iso (indicare tipo formattazione - ext4,xfs) defaults,noatime,nonempty,nofail 0 2 

  > mount /mnt/iso (per montare la directory)

  > umount /mnt/iso (per smontare la directory)

  > df -hk | grep (dir da verificare)

# creare partizione lvm thin-pool
 
  > lvcreate -L 498G -n extra storage 
    (extra - nome qualsiasi, storage - dove crearla, 100G - dimensione qualsiasi)

  > lvconvert --type thin-pool storage/extra

  > lvextend -L +500M /dev/storage/extra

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

*** Cambiare password CT
  > da terminale interno proxmox
  > pct enter (numero container)
  > passwd root
  > mettere psw nuova

*** proxy

Copiare in /etc/nginx/sites-available/www.dominio-scelto.conf 


***

  > server {
  >     listen 443;
  >     server_name (dominio scelto);
  >  
  >     ssl on;
  >     ssl_certificate /etc/letsencrypt/live/dominioscelto/fullchain.pem;
  >     ssl_certificate_key /etc/letsencrypt/live/dominioscelto/privkey.pem;
  >  
  >     proxy_redirect off;
  >     location / {
  >  	    proxy_set_header X-Forwarded-Proto https;
  >         proxy_pass https://ip-proxmox:8006;
  >      
  >         # Enable websockets for the noVNC console to work
  >         proxy_http_version 1.1;
  >	    proxy_set_header Connection $http_connection;
  >         proxy_set_header Origin http://$host;
  >	    proxy_set_header Upgrade $http_upgrade;
  >     }
  > }

***
