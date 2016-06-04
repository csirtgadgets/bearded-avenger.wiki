# Currently [blocked](https://github.com/csirtgadgets/bearded-avenger/issues/63)

# Ubuntu 16 LTS
```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X
$ sudo bash deployment/easybutton.sh
$ sudo su - cif
$ csirtg-smrt --test -r /etc/cif/rules/default/csirtg.yml
$ cif --itype ipv4
```

# Vagrant
```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X
$ export VAGRANT_VAGRANTFILE=Vagrantfile.ubuntu16
$ vagrant up && vagrant ssh
$ workon cif && cd /vagrant
$ mkdir log && cp hacking/develop.conf /hacking/local.conf
$ supervisord -c hacking/local.conf
$ cif -d -p # new window
$ csirtg-smrt -r rules/default/csirtg.yml -d --test
$ cif --itype ipv4
```