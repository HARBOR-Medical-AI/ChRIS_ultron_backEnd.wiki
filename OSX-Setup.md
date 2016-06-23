
**OSX 10.11.6**

**Make sure you are running Vagrant >= 1.8.4 [(direct link)](https://www.vagrantup.com/downloads.html)**

### Create the working directory
```
mkdir -p ~/work/vagrant/chris-ultron
cd ~/work/vagrant/chris-ultron
```

### Init the vagrant box with ubuntu 16.04 - Xenial
```
vagrant init ubuntu/xenial64
```

### Setup the configuration
```
vim Vagrant
  # private network so we can ssh in
  config.vm.network "private_network", ip: "192.168.33.10"

  
  
```

### port forwarding

### Shared folders (still needed?)
vagrant plugin install vagrant-vbguest

### Start vagrant
vagrant up

### shh in
vagrant ssh