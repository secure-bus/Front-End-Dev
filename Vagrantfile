# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # 1. Base Box
  # Using Ubuntu 22.04 LTS (jammy) as a stable base
  config.vm.box = "ubuntu/jammy64"

  # 2. Networking
  # Forwarded Port: sends host port 3000 to guest port 3000 for the Node.js app
  config.vm.network "forwarded_port", guest: 3000, host: 3000
  # Private Network: gives the VM a static IP, useful for advanced setups
  config.vm.network "private_network", ip: "192.168.33.10"

  # 3. Shared Folders (Synced Folders)
  # Your project folder ('.' on the host) is automatically synced to '/vagrant' on the VM.
  # This allows you to edit code on your host and run it inside the VM.
  config.vm.synced_folder ".", "/vagrant"

  # 4. Provider Configuration (VirtualBox)
  config.vm.provider "virtualbox" do |vb|
    # Give the VM a name
    vb.name = "pcd-js-dev-env"
    # Customize memory and CPU
    vb.memory = "2048"
    vb.cpus = 2
  end

  # 5. Provisioning (the magic!)
  # This shell script will run the first time you do 'vagrant up'
  config.vm.provision "shell", inline: <<-SHELL
    # Update package list
    sudo apt-get update

    # Install common build tools (git, curl, build-essential)
    sudo apt-get install -y git curl build-essential

    # Install Node.js 18.x from the official NodeSource repository
    curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
    sudo apt-get install -y nodejs

    # Install global NPM packages (like nodemon for auto-restarting the server)
    sudo npm install -g nodemon

    # Print installed versions for confirmation
    echo "Node.js version: $(node -v)"
    echo "npm version: $(npm -v)"
  SHELL
end