# AWS - Ubuntu 14 LTS
## From Scratch
1. install `ansible` and `aws` via pip

  ```
  $ sudo pip install awscli awsebcli ansible>=2.0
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
$ tar -zxvf bearded-avenger-X.X.X.tar.gz
$ cd bearded-avenger-X.X.X
  ```

1. copy `deployment/aws/site.yml.example` to `deployment/aws/site.yml` and fill in the variables with your VPC information

  ```
  $ cp deployment/aws/site.yml.example deployment/aws/site.yml
  ```

1. execute the bootstrap script, takes ~10m to complete..

  ```
$ bash deployment/aws/bootstrap.sh
  ```
