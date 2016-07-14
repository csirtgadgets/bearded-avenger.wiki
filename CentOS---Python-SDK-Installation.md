Follow these steps to install python sdk for bearded avenger

bash
```
$ yum -y update
$ sudo rpm -iUvh http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
$ sudo yum install -y gcc python-pip python-devel git libffi-devel openssl-devel
$ pip install -r requirements.txt
$ pip install git+https://github.com/csirtgadgets/bearded-avenger-sdk-py
```