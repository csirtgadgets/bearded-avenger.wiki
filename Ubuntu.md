# Ubuntu 14 LTS
## From Scratch
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. install  

  ```
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
$ sudo bash deployment/ubuntu14/ansible/bootstrap.sh
  ```

## Vagrant
```
$ vagrant up
$ vagrant ssh
$ cd /vagrant; vex cif supervisord -c hacking/develop.conf
$ cd /vagrant; vex cif cif-smrt --token 1234 -r rules/default -d --test # new window
$ vex cif cif -d -p
$ vex cif cif --itype ipv4 --limit 15
```