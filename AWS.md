# AWS - Ubuntu 14 LTS
## From Scratch
1. install `ansible` and `aws` via pip

  ```
  $ pip install awscli awsebcli ansible>=2.0
  ```

1. make sure `~/.aws/credentials` is configured properly with a `default` profile

  ```
[default]
region = 'us-east-1'
aws_access_key_id = XXXXXXXX
aws_secret_access_key = XXXXXXXX
  ```
1. pull the [latest release](https://github.com/csirtgadgets/bearded-avenger/releases)
1. un-tar  

  ```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X
  ```

1. copy `deployment/ubuntu14/aws.yml.example` to `deployment/ubuntu14/aws.yml` and fill in the variables with your VPC information

  ```
  $ cp deployment/ubuntu14/aws.yml.example deployment/ubuntu14/aws.yml
  ```

1. execute ansible, takes ~10m to complete..

  ```
$ cd deployment/ubuntu14
$ ansible-playbook aws.yml -vv
  ```
