# EasyButton
  ```
$ tar -zxvf cif-3.X.X.tar.gz - if you download the file from github - it will download as bearded-avenger-master.zip and therefore this command will not work.
$ cd cif-3.X.X - you can rename to cif-3.x.x after extraction.
$ sudo bash deployment/easybutton.sh
$ pip install -r requirements.txt
$ python setup.py develop

Following commands will be available
cif           
cif-gatherer  
cif-httpd     
cif-hunter    
cif-router    
cifscreds     
cifsdd        
cifs.idmap    
cifsiostat    
cif-store     
cifs.upcall   
cif-tokens 

$ mkdir -p log && cp hacking/develop.conf hacking/local.conf
$ cif-store -d --token-create-admin cif.yml
$ cif-store -d --token-create-hunter cif-router.yml
$ cif-store -d --token-create-smrt csirtg-smrt.yml
$ supervisord -c hacking/local.conf - must be in cif directory 


# new window as root
$ cif --config cif.yml -p
$ csirtg-smrt --config csirtg-smrt.yml --test -r rules/default/csirtg.yml -d
$ cif --config cif.yml --itype ipv4
  ```

# Vagrant

  ```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X
$ export VAGRANT_VAGRANTFILE=Vagrantfile.centos7
$ vagrant up && vagrant ssh
$ workon cif && cd /vagrant
$ mkdir -p log && cp hacking/develop.conf hacking/local.conf
$ cif-store -d --token-create-admin cif.yml
$ cif-store -d --token-create-hunter cif-router.yml
$ cif-store -d --token-create-smrt csirtg-smrt.yml
$ supervisord -c hacking/local.conf

# new window
$ export VAGRANT_VAGRANTFILE=Vagrantfile.centos7
$ vagrant ssh
$ workon cif && cd /vagrant
$ cif -d -p
$ csirtg-smrt --config csirtg-smrt.yml -r rules/default/csirtg.yml -d --test
$ cif --itype ipv4
  ```