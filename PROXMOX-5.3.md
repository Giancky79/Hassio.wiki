## Disable Commercial Repo
sed -i "s/^deb/\#deb/" /etc/apt/sources.list.d/pve-enterprise.list

## Add PVE Community Repo
echo "deb http://download.proxmox.com/debian/pve stretch pve-no-subscription" > /etc/apt/sources.list.d/pve-no-enterprise.list

## Remove startup message
sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

## Formattare disco da terminale in proxmox:

fdisk -l

trovate hdd da formattare

cfdisk /dev/sdx (x per partizione)

selezionare

- New - Primary - Specify size in MB

- Write

- Quit

una volta creato, passiamo all'inserimento in proxmox

da terminale digitate 

pvcreate /dev/sdb1

vgcreate Data-Storage (va bene qualsiasi nome) /dev/sdb1

Inseriamo