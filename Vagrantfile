Vagrant.configure("2") do |config|
  
  # NBD Server Configuration
  config.vm.define "nbd_server" do |server|
    server.vm.box = "ubuntu/jammy64" 
    server.vm.hostname = "nbd-server"
   #server Ip
    server.vm.network "private_network", ip: "192.168.56.10" 
    
    server.vm.provider "virtualbox" do |vb|
      vb.name = "NBD-Server-VM"
      vb.memory = "1024"
      vb.cpus = 1
    end
  end

  # NBD Client Configuration
  config.vm.define "nbd_client" do |client|
    client.vm.box = "ubuntu/jammy64" 
    client.vm.hostname = "nbd-client"
    # client Ip
    client.vm.network "private_network", ip: "192.168.56.11"
    
    client.vm.provider "virtualbox" do |vb|
      vb.name = "NBD-Client-VM"
      vb.memory = "1024" 
      vb.cpus = 1
    end
  end

end
