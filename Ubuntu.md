# Ubuntu 14 LTS
## Clean Install
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. install

  ```
$ sudo apt-get update && sudo apt-get install -y python-pip
$ sudo pip install pip --upgrade
$ sudo pip install ansible
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
$ sudo ansible-playbook -i "localhost," -c local deployment/ubuntu14/ansible/localhost.yml
$ cif -V
  ```

## Vagrant
```
$ vagrant up
$ vagrant ssh
$ cd /vagrant; vex cif supervisord -c hacking/develop.conf
$ cd /vagrant; vex cif cif-smrt -r rules/default -d --test # new window
$ vex cif cif --itype ipv4 --limit 5 -d
```