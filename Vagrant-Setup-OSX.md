
**OSX 10.11.6**

**Make sure you are running Vagrant >= 1.8.4 [(direct link)](https://www.vagrantup.com/downloads.html)**

#### Create the working directory
```
mkdir -p ~/work/vagrant/chris-ultron
cd ~/work/vagrant/chris-ultron
```

#### Init the vagrant box with ubuntu 16.04 - Xenial
```
vagrant init ubuntu/xenial64
```

#### Install Virtual box guest additions to share folders
```
vagrant plugin install vagrant-vbguest
```

#### Add vagrant sudo commands
```
sudo visudo
  Cmnd_Alias VAGRANT_EXPORTS_ADD = /usr/bin/tee -a /etc/exports
  Cmnd_Alias VAGRANT_NFSD = /sbin/nfsd restart
  Cmnd_Alias VAGRANT_EXPORTS_REMOVE = /usr/bin/sed -E -e /*/ d -ibak /etc/exports
  %admin ALL=(root) NOPASSWD: VAGRANT_EXPORTS_ADD, VAGRANT_NFSD, VAGRANT_EXPORTS_REMOVE
```

### Setup automatic hostname lookup
```
vim /private/etc/hosts
  192.168.33.10   chris-ultron
```

#### Setup the configuration
```
vim Vagrant
  # box
  config.vm.box = "ubuntu/xenial64"

  # hostname
  config.vm.hostname = "chris-ultron"

  # ip
  config.vm.network "private_network", ip: "192.168.33.10"
  
  # shared folder
  config.vm.synced_folder "/Users/nico/work/gitroot/chris-ultron-backend", "/home/ubuntu/chris-ultron-backend", type: "nfs"
```

#### Start vagrant
vagrant up

#### shh in
vagrant ssh