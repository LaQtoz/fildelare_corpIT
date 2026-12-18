
Vagrant.configure("2") do |config|
    config.vm.box = "oraclelinux/10"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"

    ### Client and Server settings
    config.vm.provider "virtualbox" do |vb|
        vb.memory = 512
        vb.cpus = 1
    end
    ## Disable vangrant share folder because we use NFS instead
    config.vm.synced_folder ".", "/vagrant", disabled: true

    ### NFS Server
    config.vm.define "nfs-server-iac" do |s|
        s.vm.hostname = "nfs-server-iac"
        s.vm.network "private_network", ip: "192.168.56.10"
        
        s.vm.provider "virtualbox" do |vb|
            vb.name = "nfs-server"
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end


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

end
