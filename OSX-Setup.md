
** OSX 10.11.6 **
**Make sure you are running Vagrant >= 1.8.4 [Download Vagrant](https://www.vagrantup.com/downloads.html)**

### Setup NFS exports
```
vim /etc/exports
  # export the whole user tree so we can access it from the VM
  /Users -network 192.168.0.0 -mask 255.255.0.0 
```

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

### Shared folders
vagrant plugin install vagrant-vbguest

### Start vagrant
vagrant up

### shh in
vagrant ssh