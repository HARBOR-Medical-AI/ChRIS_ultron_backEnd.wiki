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

### port forwarding

### Shared folders
vagrant plugin install vagrant-vbguest

### Start vagrant
vagrant up

### shh in
vagrant ssh