Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"  # Ubuntu 22.04 LTS
  config.vm.hostname = "ansible-test"
  
  # Forward ports if needed
  # config.vm.network "forwarded_port", guest: 80, host: 8080
  
  # Sync your ansible directory to the VM
  config.vm.synced_folder ".", "/vagrant"
  
  # Provider-specific configuration (VirtualBox)
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "2048"
    vb.cpus = 2
  end
  
  # Provision with Ansible (optional - can also run manually)
  # config.vm.provision "ansible" do |ansible|
  #   ansible.playbook = "site.yml"
  #   ansible.inventory_path = "hosts.ini"
  # end
end
