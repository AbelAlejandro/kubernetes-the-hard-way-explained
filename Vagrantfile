Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  machines = [
    { name: "jumpbox", ip: "192.168.56.10", ram: 512  },
    { name: "server",  ip: "192.168.56.11", ram: 2048 },
    { name: "node-0",  ip: "192.168.56.12", ram: 2048 },
    { name: "node-1",  ip: "192.168.56.13", ram: 2048 }
  ]

  machines.each do |m|
    config.vm.define m[:name] do |node|
      node.vm.hostname = m[:name]
      node.vm.network "private_network", ip: m[:ip]

      node.vm.provider "virtualbox" do |vb|
        vb.name = "kthw-#{m[:name]}"
        vb.memory = m[:ram]
        vb.cpus = 1
        vb.gui = false
      end
    end
  end
end

