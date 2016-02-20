# NEEDS SOME TLC

# CentOS 7.1
## Vagrant
1. boot vagrant

  ```
$ export VAGRANT_VAGRANT_FILE=Vagrantfile.centos
$ vagrant up
$ workon cif
$ cd /vagrant; supervisord -c hacking/develop.conf
```
1. in a separate window

  ```
$ cif -d -p
$ cd /vagrant; cif-smrt -r rules/default/drg.yml -d --test
  ```