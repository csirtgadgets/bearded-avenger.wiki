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