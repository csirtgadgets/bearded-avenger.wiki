# NEEDS SOME TLC

# CentOS 7.1
## From Scratch
## From Scratch
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. make sure the user you're running this as has sudo privileges
1. install

  ```
$ sudo yum install python-pip python-devel
$ sudo pip install ansible==1.9.4
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
$ ansible-playbook -i "localhost," -c local deployment/centos71/ansible/localhost.yml
$ cif -V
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
$ cd /vagrant; cif-smrt -r rules/default/drg.yml -d --test
  ```