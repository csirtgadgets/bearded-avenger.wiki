# Ubuntu 14 LTS
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. install  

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
$ vagrant up && vagrant ssh
$ workon cif && cd /vagrant
$ supervisord -c hacking/develop.conf
$ cif -d -p # new window
$ csirtg-smrt -r rules/default/csirtg.yml -d --test
$ cif --itype ipv4
```