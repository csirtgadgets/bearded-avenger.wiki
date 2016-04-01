# NEEDS SOME TLC

# CentOS 7.1
## From Scratch
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. install

  ```
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
$ sudo bash deployment/centos71/ansible/bootstrap.sh
  ```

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
$ cd /vagrant; cif-smrt --token 1234 -r rules/default/drg.yml -d --test
  ```