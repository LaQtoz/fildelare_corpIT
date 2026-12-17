# --------------------------------fildelare\_corpIT--------------------------------

I det här projektet har jag byggt upp en fildelningslösning för företaget CorpIT. Målet var att skapa en gemensam nätverksmapp som flera Linux-maskiner kan komma åt och dela filer genom.

Jag har arbetat med NFS, VirtualBox, Vagrant och Ansible för att skapa och konfigurera miljön.

Projektets delar



## -------------------------------- Uppgift 1 – Manuell installation av NFS --------------------------------

Jag skapade en NFS-server och två Linux-klienter i VirtualBox. Klienterna kan ansluta till serverns utdelade mapp och läsa och skriva filer.

![Delad fil i client1](screenshots/uppgift1_client1.png)

![Delad fil i client2](screenshots/uppgift1_client2.png)

![Delad fil i server](screenshots/uppgift1_server.png)



## -------------------------------- Uppgift 2 – Vagrant --------------------------------

Jag använde Vagrant för att skapa tre virtuella maskiner: en NFS-server och två klienter. Maskinerna konfigureras med hjälp av en Vagrantfile.

![Alla vms aktiva efter vagrant up](screenshots/uppgift2_vms.png)

![Alla vms upp and running efter vagrant status](screenshots/uppgift2_vagrant_status.png)



## -------------------------------- Uppgift 3 – Ansible --------------------------------

Jag använde Ansible för att automatisera konfigurationen av NFS-servern och klienterna. Med hjälp av en inventory-fil och en playbook kan maskinerna konfigureras automatiskt.

![Ansible körning](screenshots/uppgift3-ansible.png)



## -------------------------------- Uppgift 4 – Samba --------------------------------
Jag använde Samba för att göra min befintliga NFS-delade mapp tillgänglig även från min Windows-dator. På så sätt kan både Linux-maskinerna och Windows komma åt samma filer. Jag konfigurerade Samba på min manuellt skapade NFS-server och testade att skapa en fil från Windows och läsa den från Linux.

![Samba I min dator](screenshots/uppgift4_MyComputer.png)
![Samba I Serven(headless)](screenshots/uppgift4_TheServer.png)
![Samba I Client1](screenshots/uppgift4_Client1.png)

## -------------------------------- Dokumentation --------------------------------

[Uppgift 1 – NFS](uppgift1.md) - NFS
[Uppgift 2 – Vagrant](uppgift2.md) - Vagrant
[Uppgift 3 – Ansible](uppgift3.md) - Ansible
[Uppgift 4 – Samba](uppgift4.md)
[Reflektioner](reflektioner.md)