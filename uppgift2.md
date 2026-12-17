## Skapa virtuella maskiner med Vagrant

Jag började med att skapa en Vagrantfile med hjälp av kod och kunskaper från tidigare lektioner.

Skillnaden den här gången var att jag behövde skapa tre virtuella maskiner istället för två: en NFS-server och två klienter.

Jag ändrar också inställningarna för hur mycket minne och processorkraft varje maksin får använda.


------------------------------------------------------------------------------------------------

### Client and Server settings
Jag gav varje maskin 512 MB RAM och 1 CPU


config.vm.provider "virtualbox" do |vb|
    vb.memory = 512
    vb.cpus = 1
end


------------------------------------------------------------------------------------------------

### NFS Server
Jag skapar en server som heter nfs-server-iac med IP-adressen 192.168.56.10


    config.vm.define "nfs-server-iac" do |s|
        s.vm.hostname = "nfs-server-iac"
        s.vm.network "private_network", ip: "192.168.56.10"
        
        s.vm.provider "virtualbox" do |vb|
            vb.name = "nfs-server"
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end


------------------------------------------------------------------------------------------------

### NFS Clienter
Jag skapar också klienterna med namn: 
    nfs-clinet-iac  med IP-adress 192.168.56.50
och 
    nfs-client2-iac med IP-adress 192.168.56.51

### NFS Client 1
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

------------------------------------------------------------------------------------------------

## Startar mina Virtuella maskiner
När jag var klar med min Vagrantfile gick jag till projektmappen i terminalen och körde:

    vagrant up

Vagrant skapade då de tre virtuella maskinerna i VirtualBox.

Jag kunde kontrollera maskinerna med:

    vagrant status

------------------------------------------------------------------------------------------------

## Ubuntu
Jag använde Ubuntu för att ansluta till de olika virtuella maskinerna via SSH.

NFS-server:

    ssh vagrant@192.168.56.10

Client 1:

    ssh vagrant@192.168.56.50

Client 2:

    ssh vagrant@192.168.56.51

Allas IP-adresser skapade jag I Vagrant så det är lätt att hitta dem.

På så sätt kunde jag ansluta till alla tre maskinerna och fortsätta konfigurera dem.