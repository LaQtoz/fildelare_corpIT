## -------------------------------- FÖR SERVER OCH CLIENTS --------------------------------

## Skapa virtuella maskiner i VirtualBox
Jag börjar med att klona en existerande VM 

- Jag: vbox list vms
"linux_dba" {8f8d1859-323a-4769-ae27-e57794c825f8}
"nfs_server_dba26" {fbccc7bc-0e62-4508-bb70-5bd2db798a8b}

- och använder linux_dba

vbox clonevm linux_dba --name nfs_server_lab --register
vbox clonevm linux_dba --name nfs_client1_lab --register
vbox clonevm linux_dba --name nfs_client2_lab --register

- och klonar ut:

nfs_server_lab – NFS-server
nfs_client1_lab – Klient 1
nfs_client2_lab – Klient 2

## Ändra MAC-adresser
Jag genererar en ny MAC-adress i virtualbox för den nya maskinerna
I Oracle Virtualbox inställningar -> Expert -> Nätverk -> Mac-adress (trycker på de blå pilarna)



## Ta reda på IP-adresser
Jag startade maskinerna och använde följande kommando i varje Linux-maskin:

ip a

- Och får ut följande IP-adresser

nfs_server_lab IP: 192.168.0.187 /24
nfs_client1:lab IP: 192.168.0.190 /24
nfs_client2:lab IP: 192.168.0.191 /24


## Ta bort gamla Podman-images
För att frigöra diskutrymme tog jag bort de lokala Podman-images som fanns i de nya virtuella maskinerna:

podman rmi --all --force


## -------------------------------- BARA FÖR SERVERN --------------------------------

## Anpassa och starta serven
Starta serven
- vbox startvm "nfs_server_lab" --type headless
- ssh nfs_server_lab

Används när serven är cofigurerad
##
--------------------------------

## Jag anpassar maskinens resurser
vbox modifyvm "nfs_server_lab" --memory 512 --cpus 1 --vram 16


## Tar bort grafiska element då den körs headless
VBoxManage modifyvm "nfs_server_lab" --graphicscontroller vmsvga --accelerate3d off


## Och för att kontrollera inställningarna
VBoxManage showvminfo "nfs_server_lab" | grep -Ei 'memory|cpus|vram'


## Sedan kör jag den headless (utan grafiska element)
vbox startvm "nfs_server_lab" --type headless

- Detta gör att jag kan köra den virtuella maskinen utan att behöva använda de vanliga VirtualBox-fönstret.


## Ansluter serven till SSH
I min host machine så lägger jag permanent in den nya serven i min SSH-konfig

    vim ~/.ssh/config

Host nfs_server_lab
    HostName 192.168.0.187
    User jesper
    Port 22

- Som nu gör att jag kan ansluta till serven med:

ssh nfs_server_lab


## Jag ändrar standard start läget så vi inte startar serven med grafiska element

sudo systemctl set-default multi-user.target


## Jag ser till att aktivera password authentication med:
sudo vim /etc/ssh/sshd_config


## Installerar nfs-verktyg
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server


## NFS Setup
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share


## Jag konfigurerar vilka klienter som får ansluta
Jag öppnade NFS-konfigurationen:

    sudo vim /etc/exports

Jag lade till följande rad:

    /srv/nfs/share 192.168.0.190(rw,sync,no_subtree_check) 192.168.0.191(rw,sync,no_subtree_check)
- Nu får båda klienterna använda den delade mappen

rw = klienterna får läsa och skriva filer.
sync = ändringar skrivs till lagringen innan servern bekräftar dem.
no_subtree_check = stänger av en extra kontroll av katalogstrukturen.


## Jag exporterar allt från /etc/exports 

    sudo exportfs -ra

    sudo exportfs -v


## Tillåt NFS i brandväggen
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload


# check default port 
sudo firewall-cmd --info-service=nfs


## Jag gjorde en sista check för att se att allt kördes
sudo systemctl is-enabled nfs-server
sudo systemctl is-active nfs-server

Resultatet visade enabled och active.


## -------------------------------- FÖR CLIENTEN --------------------------------

Jag utförde följande steg på både nfs_client1_lab och nfs_client2_lab.

## Installerar NFS-verktyg
sudo dnf install -y nfs-utils

## Skapar monteringsmappen
sudo mkdir -p /mnt/nfs/share

## Monterar den delade mappen
sudo mount -t nfs 192.168.0.187:/srv/nfs/share /mnt/nfs/share

- För att kontrollera att monteringen fungerade använder jag:

     findmnt /mnt/nfs/share


## Automatisk montering vid omstart
För att göra monteringen mer permanent och automatisk när man startar klienten så gjorde jag:

Jag öppnade filen /etc/fstab på båda klienterna:

    sudo vim /etc/fstab

och lägger till följande rad:

    192.168.0.187:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev  0  0

Sedan startade jag om klienterna och kontrollerade med:

    findmnt /mnt/nfs/share

och ser att allt fungerar



## -------------------------------- Konfigurera rättigheterna hos den delade mappen --------------------------------

Jag skapade gruppen nfsusers med samma grupp-ID på alla tre maskiner:

    sudo groupadd -g 2000 nfsusers
    sudo usermod -aG nfsusers jesper

Jag kontrollerade att användaren tillhörde gruppen:

id jesper

På servern ändrade jag sedan gruppen och rättigheterna för den delade mappen:

    sudo chgrp -R nfsusers /srv/nfs/share
    sudo chmod -R 775 /srv/nfs/share

Jag aktiverade även setgid på mappen:

    sudo chmod g+s /srv/nfs/share

Det gör att nya filer och mappar som skapas där automatiskt får gruppen nfsusers.

