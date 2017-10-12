
### First get familiar with AWS (if you are not familiar):
[Tutorial: starting and connecting to a machine on AWS](Test_AWS-Ubuntu-Virtual-Machine)

### Run the following AMI: --TODO LINK PUBLIC [later] OF -- lukasz-codalab-3

### Contents
- [Opening ports 80 and 443 to allow access using browser](#Opening-ports-80-and-443-to-allow-access-using-browser)
- [Editing .env file](#Editing-env-file)

***


## Opening ports 80 and 443 to allow access using browser

### Select your machine, and click the security group 'launch-wizard-XX':

![](https://github.com/codalab/codalab-competitions/wiki/images/storage_AWS1.png)

### Right-click on the rule, and select 'edit inbound rules'

![](https://github.com/codalab/codalab-competitions/wiki/images/storage_AWS2.png)

### Click 'Add rule' and select HTTP, then add HTTPS rule, and save.

![](https://github.com/codalab/codalab-competitions/wiki/images/storage_AWS3.png)

## Editing env file

Connect to the server, then:
```bash
cd src
cd codalab-competitions
ls -la
```
The .env file contains Codalab configuration.

Click your instance and copy the address 'Public DNS (IPv4)'
You need to edit the .env file, go to the CODALAB_SITE_DOMAIN field and put your DNS, e.g.:
```bash
CODALAB_SITE_DOMAIN=ec2-54-153-46-119.us-west-1.compute.amazonaws.com
```
Save the file and exit. Then run

```bash
docker-compose up -d
```
each time you edit .env file to restart the services.

You should be now able to access the codalab website at your DNS, e.g.:
http://ec2-54-193-41-242.us-west-1.compute.amazonaws.com