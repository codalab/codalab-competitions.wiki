*Note:* this assumes you are a member of the AutoDL project on the Google Cloud Platform. The ready to use worker instance is not currently public.

# Creating the new GPU Worker

- Start from your Google Cloud Storage Control Panel, and click `VM Instances` under `Compute Engine` in the side menu

![image](https://user-images.githubusercontent.com/28552312/61918016-a9805280-af04-11e9-9374-8cc98d9ba9e4.png)

- Select `Create Instance` from the top menu

![image](https://user-images.githubusercontent.com/28552312/61918081-eea48480-af04-11e9-9a6c-87a45334410e.png)

- Setup your machine name, region, and specs. We recommend one of the higher memory options. 4vCPU's and 26GB of RAM should be fine

![image](https://user-images.githubusercontent.com/28552312/61918113-185dab80-af05-11e9-98ba-926d252a5f76.png)

- Under CPU Platform and GPU:
  * Select Intel Broadwell or better
  * Select `Add GPU` and add a Nvidia Tesla P100

![image](https://user-images.githubusercontent.com/28552312/61918213-712d4400-af05-11e9-962f-e32bfaff3583.png)

- Select change under boot-disk:

![image](https://user-images.githubusercontent.com/28552312/61918239-8904c800-af05-11e9-93cd-0790f5318c8d.png)

- Choose `Custom Images`

- Select `codalab-nvidia-gpu-4` (The size of the disk should automatically adjust)

![image](https://user-images.githubusercontent.com/28552312/61918281-af2a6800-af05-11e9-847f-a2f2cd88e8d0.png)

- No other options need to be selected, submit the form and create the instance

# Configuring the new GPU Worker

- SSH into the GPU worker by using the SSH button in the Google Cloud Control Panel

![image](https://user-images.githubusercontent.com/28552312/61918391-0a5c5a80-af06-11e9-803d-1b3b8af406b9.png)

- Add your user to Docker's user group: `$ sudo usermod -aG docker $USER`

![image](https://user-images.githubusercontent.com/28552312/61918443-442d6100-af06-11e9-8847-188b02f2293e.png)

- Relogin through SSH

- Bring down the running worker that's created automatically: `nvidia-docker stop compute_worker`

![image](https://user-images.githubusercontent.com/28552312/61918489-6b842e00-af06-11e9-86ff-34fcd8a7b137.png)

- Remove the worker image that's created automatically: `nvidia-docker rm compute_worker`

![image](https://user-images.githubusercontent.com/28552312/61918507-7dfe6780-af06-11e9-946b-a3c998088248.png)

- Create a configuration file named `.env` and save it with the following content:

```
BROKER_URL = <YOUR_BROKER_URL>
BROKER_USE_SSL = True
```

- Run the following command:

```
    mkdir -p /tmp/codalab && nvidia-docker run \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v /var/lib/nvidia-docker/nvidia-docker.sock:/var/lib/nvidia-docker/nvidia-docker.sock \
    -v /tmp/codalab:/tmp/codalab \
    -d \
    --name compute_worker \
    --env-file .env \
    --restart unless-stopped \
    --log-opt max-size=50m \
    --log-opt max-file=3 \
    codalab/competitions-v1-nvidia-worker:v1.5-compat
```

/!\ On Codalab v1.8, replace the last line by `codalab/competitions-v1-nvidia-worker:latest` /!\

![image](https://user-images.githubusercontent.com/28552312/61918583-be5de580-af06-11e9-8734-241243f6107f.png)

- Check logs with `nvidia-docker logs -f --tail=100 compute_worker` to ensure it connected fine

![image](https://user-images.githubusercontent.com/28552312/61918624-dafa1d80-af06-11e9-81d5-3017822a2f71.png)

If you see:

```
[2019-07-26 00:35:48,575: ERROR/MainProcess] consumer: Cannot connect to amqp://fb691c30-8941-40d9-8ea4-034f15340034:**@backup.chalearn.org:5672/aa2897e9-64fd-447d-b1cb-7159d8e3aed8: t
imed out.
Trying again in x seconds...
```

Ensure that the network tag `allow-rabbitmq-and-flower` is added to the WEBSERVER (not the GPU worker) if working under the AutoDL project on the Google Cloud Platofrm. This allows rabbitmq/rabbit/flower to connect to workers

If under a different project or operating on your own, make sure the ports used by rabbitmq/rabbitmq-management/flower are open (5672/15672/5555) by default

