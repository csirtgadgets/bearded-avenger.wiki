# CentOS 7
  ```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X
$ sudo bash deployment/easybutton.sh
  ```

# Vagrant

  ```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X
$ export VAGRANT_VAGRANTFILE=Vagrantfile.centos7
$ vagrant up && vagrant ssh
$ workon cif && cd /vagrant
$ supervisord -c hacking/develop.conf
$ cif -d -p # new window
$ csirtg-smrt -r rules/default/csirtg.yml -d --test
$ cif --itype ipv4
  ```