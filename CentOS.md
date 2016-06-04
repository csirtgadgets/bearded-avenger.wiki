# NEEDS SOME TLC

# CentOS 7
## From Scratch
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. install

  ```
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
$ sudo bash deployment/easybutton.sh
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
$ cd /vagrant; csirtg-smrt -d --test -r rules/default/csirtgio.yml
  ```