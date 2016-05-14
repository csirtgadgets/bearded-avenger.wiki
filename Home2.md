```bash
$ pip install -r requirements.txt supervisor==3.2.1
$ python setup.py develop
$ cp hacking/develop.conf hacking/local.conf
$ cif-storage -d --store sqlite --token-create-admin cif.yml
$ cif-storage -d --store sqlite --token-create-smrt cif-smrt.yml
$ cif-storage -d --store sqlite --token-create-hunter cif-hunter.yml
$ supervisord -c hacking/local.conf
$ cif --config cif.yml -p
$ cif-smrt --config cif-smrt.yml --test -r rules/default/csirtg.yml --feed port-scanners -d
$ cif --config cif.yml --itype ipv4
```