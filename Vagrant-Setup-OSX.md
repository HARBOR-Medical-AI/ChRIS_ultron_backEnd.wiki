
**OSX 10.11.6**

**IMPORTANT: Make sure you are running Vagrant >= 1.8.4 [(direct link)](https://www.vagrantup.com/downloads.html)**

#### Get chris-ultron-backend (optional)
```
mkdir -p ~/work/gitroot
cd ~/work/gitroot
git clone https://github.com/FNNDSC/ChRIS_ultron_backEnd.git chris-ultron-backend
```

#### Create the vagrant working directory
```
mkdir -p ~/work/vagrant/chris-ultron
```

Get the configuration scripts from the `chris-ultron-backend` source.

***IMPORTANT: sure to adjust the shared folder to your setup in Vagrantfile***
```
cd ~/work/vagrant/chris-ultron
cp -rv ~/work/gitroot/chris-ultron-backend/utils/vagrant/* .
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

#### Start vagrant
vagrant up

#### Test the setup
```
vagrant ssh
cd ~/chris-ultron-backend/chris_backend
python migrate test
```