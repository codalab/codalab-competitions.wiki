# Backup RabbitMQ settings
Go to http://<instance_ip>:<rabbitmq_admin_port>/api/definitions and save the reponse (enter login and password as in .env)
![image](https://github.com/codalab/codalab-competitions/assets/7440668/72eb2b73-768d-4ee5-b42b-280ff2b63af3)

# Switch the instance to maintenance mode and waiting until all submissions processed

[maintenance mode](https://github.com/codalab/codalab-competitions/wiki/Maintenance-mode)

# Stop and remove RabbitMQ's contaner and data

```
docker-compose stop rabbit && docker-compose rm rabbit
rm -rvf .var/data/rabbitmq/*
```

# Switch to the lastest RabbitMQ version

```
git pull
docker build rabbit
docker-compose up -d
```

# Restore the backup settings
Connect to the instance by ssh and upload your json file at 1st step, execute :

```
curl -u <login>:<password> -H "Content-Type: application/json" -X POST -T autodl_definitions.json http://localhost:<rabbit_admin_port>/api/definitions
```

You can check if successed by doing the 1st step.

# Switch off the maintenance mode

Remove the maintenance file

[maintenance mode](https://github.com/codalab/codalab-competitions/wiki/Maintenance-mode)

Verify if your submission can be processed.