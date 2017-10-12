
### First get familiar with AWS (if you are not familiar):
[Tutorial: starting and connecting to a machine on AWS](Test_AWS-Ubuntu-Virtual-Machine)

### Run the following AMI: --TODO LINK--

### Contents
- [Opening ports 80 and 443 to allow access using browser](#Opening-ports-80-and-443-to-allow-access-using-browser)
- [Editing .env file](#Editing-.env-file)

***


## Opening ports 80 and 443 to allow access using browser

### Select your machine, and click the security group 'launch-wizard-XX':

![](https://github.com/codalab/codalab-competitions/wiki/images/storage_AWS1.png)

### Right-click on the rule, and select 'edit inbound rules'

![](https://github.com/codalab/codalab-competitions/wiki/images/storage_AWS2.png)

### Click 'Add rule' and select HTTP, then add HTTPS rule, and save.

![](https://github.com/codalab/codalab-competitions/wiki/images/storage_AWS3.png)

## Editing .env file
Connect to the server, then:
```bash
cd src...
ls
```

The .env file contains Codalab configuration.
You need to edit dns.

Then run
```bash
docker-compose up -d
```
each time you edit .env file to restart the services.