# Testing
```
$ sudo su - cif
$ cif -V
$ ps aux | grep cif   # make sure cif-router/cif-httpd/cif-storage, etc are running
$ cif-smrt -r /etc/cif/rules/default/drg.yml -f ssh -d --test

# find an address from https://www.dragonresearchgroup.org/insight/sshpwauth.txt
$ cif -q 188.10.149.221
```