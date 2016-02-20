# NEEDS SOME TLC

# CentOS 7.1
## Vagrant
```
$ export VAGRANT_VAGRANT_FILE=Vagrantfile.centos
$ vagrant up
$ workon cif
$ cd /vagrant; supervisord -c hacking/develop.conf
$ cif-smrt -r rules/default -d --test
$ cd /vagrant; vex cif cif-smrt -r rules/default -d --test # new window
$ vex cif cif -d -p
```