
## Efter att jag har använt vagrant up för första gången så måste jag förbereda SSH-anslutningen för Ansible.
Från projektmappen i Ubuntu/WSL kör jag följande kommandon:

- Skapa en mapp för SSH-nycklarna
mkdir -p ~/.ssh/vagrant

- Kopiera de nya SSH-nycklarna från Vagrant
cp .vagrant/machines/nfs-server-iac/virtualbox/private_key ~/.ssh/vagrant/server_key
cp .vagrant/machines/nfs-client-iac/virtualbox/private_key ~/.ssh/vagrant/client1_key
cp .vagrant/machines/nfs-client2-iac/virtualbox/private_key ~/.ssh/vagrant/client2_key

- Ge SSH-nycklarna rätt behörigheter
chmod 700 ~/.ssh ~/.ssh/vagrant
chmod 600 ~/.ssh/vagrant/*

- Testa att Ansible kan ansluta till alla tre maskiner
ansible all -i inventory.ini -m ping


------------------------------------------------------------------------------------------------

## Konfigurera NFS med Ansible
I den här uppgiften använde jag Ansible för att automatisera konfigurationen av NFS-servern och de två klienterna som skapades med Vagrant i uppgift 2.

I stället för att ansluta till varje virtuell maskin och konfigurera allt manuellt använder jag en inventory-fil och en playbook. Ansible ansluter till maskinerna via SSH och utför konfigurationen.

------------------------------------------------------------------------------------------------

## Inventory.ini
Jag skapade en inventory-fil som innehåller information om de virtuella maskinerna, till exempel deras IP-adresser, SSH-nycklar och vilka grupper de tillhör.

Maskinerna delas upp i två grupper:

- nfs_server – innehåller NFS-servern.
- nfs_client – innehåller de två klienterna.

nfs_server – innehåller NFS-servern.
    [nfs_server]
    nfs-server-iac ansible_host=192.168.56.10 ansible_ssh_private_key_file=~/.ssh/vagrant/server_key

nfs_client – innehåller de två klienterna.
    [nfs_client]    
    nfs-client-iac ansible_host=192.168.56.50 ansible_ssh_private_key_file=~/.ssh/vagrant/client1_key
    nfs-client2-iac ansible_host=192.168.56.51 ansible_ssh_private_key_file=~/.ssh/vagrant/client2_key

I filen angav jag även gemensamma variabler som används av playbooken, till exempel serverns IP-adress, sökvägen till utdelningen och gruppens namn och GID.    
    
    [all:vars]
    ansible_user=vagrant
    ansible_ssh_common_args='-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
    nfs_server_ip=192.168.56.10
    nfs_client_ip=192.168.56.0/24
    nfs_export_path=/srv/nfs/shared
    nfs_mount_path=/home/vagrant/Documents/Shared
    nfs_gid=2000
    nfs_group=nfsshare

------------------------------------------------------------------------------------------------

## Playbook YML
Om jag ska förstår mig på YML rätt så konfigurerar vi för NFS-serven, sedan NFS-klienterna.

- Vi installerar NFS verktygen
- Vi skapar gruppen nfsshare
- Lägger till användaren vagrant i gruppen.
- Skapar utdelningsmappen /srv/nfs/shared och ställer in rättigheter.
- Konfigurerar NFS-utdelningen i /etc/exports.
- Kontrollerar om brandväggen är aktiv och öppnar i så fall för NFS.
- Lägger till monteringen i /etc/fstab så att den finns kvar efter omstart.
- Skapar monteringsmappen /home/vagrant/Documents/Shared.
- Monterar utdelningen från NFS-servern.
- Lägger till monteringen i /etc/fstab så att den finns kvar efter omstart.

Vi gör alla steg vi tog när vi gjorde det manuelt förut och gör de separat för Klienterna och Serven.

------------------------------------------------------------------------------------------------
## Playbook premissions
I min nfs.yml konfigurerar jag även användar- och gruppbehörigheter.

- Jag skapar en gemensam grupp som heter nfsshare
- lägger till användaren vagrant i gruppen på alla tre maskinerna
- Jag använder samma GID eller gruppens ID = (2000)
- På NFS-servern ställer jag in rättigheterna för den delade mappen med mode: "2770". Det innebär att ägaren och gruppen får läsa, skriva och komma åt filer, medan andra användare inte får åtkomst.