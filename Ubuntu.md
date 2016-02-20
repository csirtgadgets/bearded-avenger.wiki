# Ubuntu 14 LTS
## Clean Install [localhost]
```
$ sudo apt-get update && sudo apt-get install -y python-pip
$ sudo pip install ansible
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
$ sudo ansible-playbook -i "localhost," -c local deployment/ansible/ubuntu.yml
$ cif -V
```

## Vagrant
```
$ vagrant up
$ vagrant ssh
$ workon cif
$ cd /vagrant; supervisord -c hacking/develop.conf
$ cif-smrt -r rules/default -d --test # new window
$ cif --itype ipv4 --limit 5 -d
```