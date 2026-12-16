
Jag började med att skapa en Vagrantfile med hjälp av kod och kunskaper från tidigare lektioner.

Skillnaden den här gången var att jag behövde skapa två klienter istället för en. Jag ändrade även inställningarna för hur mycket minne och processorkraft varje virtuell maskin skulle använda.
################################################################################# 


### Client and Server settings
#################################################################################
## Jag gav varje maskin 512 MB RAM och 1 CPU
#################################################################################

    config.vm.provider "virtualbox" do |vb|
        vb.memory = 512
        vb.cpus = 1


### NFS Server
#################################################################################
## Jag skapar en server som heter nfs-server-iac med IP-adressen 192.168.56.10
#################################################################################

    config.vm.define "nfs-server-iac" do |s|
        s.vm.hostname = "nfs-server-iac"
        s.vm.network "private_network", ip: "192.168.56.10"
        
        s.vm.provider "virtualbox" do |vb|
            vb.name = "nfs-server"
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end



### NFS Client 1
#################################################################################
## Jag skapar också klienterna med namn: 
nfs-clinet-iac  med IP-adress 192.168.56.50
och 
nfs-client2-iac med IP-adress 192.168.56.51
#################################################################################

    config.vm.define "nfs-client-iac" do |s|
        s.vm.hostname = "nfs-client-iac"
        s.vm.network "private_network", ip: "192.168.56.50"
        
        s.vm.provider "virtualbox" do |vb|
            vb.name = "nfs-client1"
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end


### NFS Client 2
    config.vm.define "nfs-client2-iac" do |s|
        s.vm.hostname = "nfs-client2-iac"
        s.vm.network "private_network", ip: "192.168.56.51"

        s.vm.provider "virtualbox" do |vb|
            vb.name = "nfs-client2"
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end


#################################################################################
## Sedan startar jag up dem i bash med vagrant up. Vagrant up skapar då mina 3 virtuella maskiner i VirtualBox.