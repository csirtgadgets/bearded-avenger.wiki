# Vagrant
## Ubuntu14
```
$ vagrant up
$ vagrant ssh
$ cd /vagrant; vex cif supervisord -c hacking/develop.conf
$ cd /vagrant; vex cif cif-smrt --token 1234 -r rules/default -d --test # new window
$ vex cif cif -d -p
$ vex cif cif --itype ipv4 --limit 15
```