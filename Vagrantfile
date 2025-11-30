Vagrant.configure("2") do |config|
  config.vm.box = "utm/bookworm"
  config.vm.box_version = "0.0.2"
  config.vm.hostname = "masterdebian"
  config.vm.network "private_network", ip: "192.168.56.11"

  config.vm.provider :utm do |utm|
    utm.memory = 6144
  end
end
