## -------------------------------- FÖR HOST OCH CLIENTS --------------------------------

## Jag börjar med att klona en existerande VM 
vbox list vms
"linux_dba" {8f8d1859-323a-4769-ae27-e57794c825f8}
"nfs_server_dba26" {fbccc7bc-0e62-4508-bb70-5bd2db798a8b}

vbox clonevm linux_dba --name nfs_server_lab --register
vbox clonevm linux_dba --name nfs_client1_lab --register
vbox clonevm linux_dba --name nfs_client2_lab --register

## Jag genererar en ny MAC-adress i virtualbox för den nya VMn
I inställningar -> Exptert -> Nätverk -> Mac-adress (trycker på de blå pilarna)

## Jag går in i den nya VMn och hittar dens ip
I den nya VMn så kör jag: ip a
nfs_server_lab IP: 192.168.0.187 /24
nfs_client1:lab IP: 192.168.0.190 /24
nfs_client2:lab IP: 192.168.0.191 /24

## Inne i den nya VMn så rensar jag den med:
podman rmi --all --force

## Jag ser till att enabla password authentication med:
sudo vim /etc/ssh/sshd_config


## -------------------------------- BARA FÖR SERVEN --------------------------------

Starta serven
- vbox startvm "nfs_server_lab" --type headless
- ssh nfs_server_lab

## Jag sshar in i den nya maskinen men dens ip och väljer Yes
ssh <namn>@ IP-adressen

## I min host machine så lägger jag permanent in den nya serven
vim ~/.ssh/config

Host nfs_server_lab
    HostName <server_ip>
    User <server_user>
    Port 22

## Jag ställer jag in maskinens resurser 
vbox modifyvm "nfs-server_lab" --memory 512 --cpus 1 --vram 16

## Tar bort graphisca element då den körs headlness
VBoxManage modifyvm "nfs_server_lab" --graphicscontroller vmsvga --accelerate3d off

## Verifierar
VBoxManage showvminfo "nfs_server_lab" | grep -Ei 'memory|cpus|vram'

## Sedan kör jag den headless
vbox startvm "nfs_server_lab" --type headless

## och kör
sudo systemctl set-default multi-user.target

## Installerar
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server

## NFS Setup
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share

## -------------------------------- FÖR CLIENTEN --------------------------------

ssh 

server ip: 192.168.0.187/24


sudo vim /etc/exports

# add this to the exports file 
/srv/nfs/share <clients_ip>/24(rw,sync,no_subtree_check)




































## Vi vill skapa tre virtuella maskiner med hjälp utav Vagrantfile som är baserad på den vi gjorde på genomgångarna. Alla maskiner använder Oracle Linux 10. Genom att följa lektionernas exempel skapade jag följande maskiner:
NFS-server (IP 192.168.56.10)
Clinet 1 (IP 192.168.56.50)
CLinet 2 (IP 192.168.56.51)

(I Ubuntu)
Client1:
ssh vagrant@192.168.56.50

Client2:
ssh vagrant@192.168.56.51

NFS-servern:
ssh vagrant@192.168.56.10


#################################################################################

## Jag installerade NFS på serven med:
Sudo dnf install nfs-utils -y
(-y för att säga yes på allt)


## Sedan aktiviterade jag NFS tjänsten med:
sudo systemctl enable --now nfs-server


## Efter det så skapade jag mappen som ska delas:
sudo mkdir -p /srv/nfs/shared


## Jag ändrade allowances i /etc/exports med:
/srv/nfs/shared 192.168.56.0/24(rw,sync)

Nu får maskinerna i närverket läsa och skriva i den delade mappen.

 
#################################################################################

## Jag installerar NFS på clients:
Sudo dnf install nfs-utils -y


## Jag skapar mappen där NFS delningen monteras:
mkdir -p ~/Documents/Shared


## Sedan monterar jag servens delade mappar:
sudo mount 192.168.56.10:/srv/nfs/shared /home/vagrant/Documents/Shared


#################################################################################

## Efter det så testade jag fildelningen från CLient 1:
touch ~/Documents/Shared/hello-from-client1.txt

## Exitar ut ur client 1 och hoppar in i client 2 och gör en:
ls ~/Documents/Shared och ser hello-from-client1.txt


#################################################################################
Video test
## Jag hoppar in i Client1