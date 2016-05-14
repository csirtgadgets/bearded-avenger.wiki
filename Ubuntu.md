# Ubuntu 14 LTS
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. install  

  ```
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
$ sudo bash deployment/ubuntu14/bootstrap.sh
$ sudo su - cif
$ cif-smrt --config /etc/cif/cif-smrt.yml --test -r rules/default/csirtg.yml -f port-scanners
$ cif --itype ipv4
  ```