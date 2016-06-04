# Vagrant
```
$ vagrant up && vagrant ssh
$ workon cif && cd /vagrant
$ supervisord -c hacking/develop.conf
$ cif -d -p # new window
$ csirtg-smrt -r rules/default/csirtg.yml -d --test
$ cif --itype ipv4
```