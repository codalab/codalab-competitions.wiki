Related posts:
* [Commands-and-Reference-Guide](https://github.com/codalab/codalab-competitions/wiki/Developers-Instance-Hosts---Commands-and-Reference-Guide) for common docker debug commands and docker container information.
* [Sample competition bundle](https://github.com/madclam/AutoDL_competition_bundle_mini/blob/master/AutoDL_competition_bundle_mini.zip) and [Sample submissions](https://github.com/madclam/AutoDL_baselines).

# Restoring a VM from Snapshots on Google Cloud Storage

## Step 1: Creating a new VM from a backed-up VM

* Start from your Google Cloud Storage Control Panel, and click `VM Instances` under `Compute Engine` in the side menu

<img src="https://user-images.githubusercontent.com/11784999/61740648-736d9200-ad8f-11e9-85b9-3f9ce1d24f4e.png" alt="img" width="400"/>

* Select create new instance on the top menu

<img src="https://user-images.githubusercontent.com/28552312/61484517-f0de7000-a953-11e9-9dda-a44e4a3c7e98.png" alt="img" width="400"/>

* Configure your machine options and name. We recommend for a production level Codalab server with heavy traffic between 4-8 vCpus/Cpus and between 16-32GB of RAM.

<img src="https://user-images.githubusercontent.com/28552312/61484636-2a16e000-a954-11e9-8392-9efa55d81c32.png" alt="img" width="400"/>

* Under boot disk, select change

<img src="https://user-images.githubusercontent.com/28552312/61484689-46b31800-a954-11e9-96e0-62d1be0cbe8b.png" alt="img" width="400"/>

* Select the `snapshots` tab.

* Select the snapshot you wish to restore from. They will display the date they were created here as well.

<img src="https://user-images.githubusercontent.com/11784999/61739200-81191c80-ad7b-11e9-87a0-456351d61c09.png" alt="img" width="500"/>

* Ensure the disk size and type is correct and submit the form. Note: We recommend at least 50+ gb of disk space.

<img src="https://user-images.githubusercontent.com/28552312/61484883-a8738200-a954-11e9-9ebb-dc60acacf9a2.png" alt="img" width="400"/>

* Under firewall configuration, enable HTTP/HTTPS traffic

<img src="https://user-images.githubusercontent.com/28552312/61484958-d8228a00-a954-11e9-8182-eadae21efc94.png" alt="img" width="400"/>

* Expand `Management, Security, Disks, Networking, Sole Tenancy`

![image](https://user-images.githubusercontent.com/28552312/61918912-2103b100-af08-11e9-8bfb-02e73162bbb4.png)

* Add the tag `allow-rabbitmq-and-flower` under network tags. (This allows RabbitMQ/Celery/Etc to communicate with workers)

<img src="https://user-images.githubusercontent.com/28552312/61918980-72ac3b80-af08-11e9-977c-384bc1c00e50.png" width="400"/>

* Submit the form and create your new instance from a snapshot backup.

## Step 2: Configuring the restored VM by editing the .env file

* SSH into the instance via the SSH button from the instances menu

<img src="https://user-images.githubusercontent.com/11784999/61739339-c2a9c780-ad7b-11e9-9f46-c8472baeb848.png" alt="img" width="900"/>

* Change directory to the Ubuntu user's `codalab-competitions` directory. (Note if you SSH in under the user `Ubuntu` it's in the same directory as you will be)

<img src="https://user-images.githubusercontent.com/28552312/61485163-4bc49700-a955-11e9-9289-e850b8c55ae0.png" alt="img" width="550"/>

* If you are **practicing backup recovery** and/or will **not be using the same URL as the original instance** that was backed up OR, if the restored instance has a new different IP address not pointing (yet) to the original URL
(e.g. autodl.lri.fr), then you need to edit the Docker environment configuration file (.env) to use the new VM in the mean time.  Sudo is not needed if SSH'ed in as Ubuntu. (To do that you need an editor, if you hate vim, run `sudo apt install emacs` to get emacs).

<img src="https://user-images.githubusercontent.com/28552312/61485333-b8d82c80-a955-11e9-916b-e02b7e86736c.png" alt="img" width="550"/>

* Change all references of the domain name of the original instance to the new instance IP (or the new URL if you already have a URL pointing to the right IP address). The most important setting is `CADDY_DOMAIN` as this is what Caddy will try to serve. If the DNS/IP it's trying to serve doesn't match the IP it is being served from, it will not work. You will see a message like `autodl.lri.fr is not served from this instance`. Make sure if using an IP to append `:80` on the end to specify not to use SSL. Otherwise you will receive an SSL error as it will try to run with SSL enabled, but not be able to retrieve a certificate.

<img src="https://user-images.githubusercontent.com/28552312/61485511-33a14780-a956-11e9-97b5-edd4e7636cb5.png" alt="img" width="550"/>

* WARNING: Google cloud creates a NEW DYNAMIC IP every time you restore your VM, so unless you had a static IP assigned, you need to redo this procedure every time you restart your VM. Here is the [procedure to request a static IP](https://github.com/codalab/codalab-competitions/wiki/Setting-up-Static-IPs-on-Google-Cloud).

* If you want to assign a new URL, then instead of the IP address, put the new URL in `CADDY_DOMAIN`. Do not forget to create an A record to make your URL point to the correct IP address at your ISP. Here is how it is done at Moniker (it may take a while for the DNS to propagate):

<img width="872" alt="Arecord" src="https://user-images.githubusercontent.com/7594063/62573950-220fd900-b84c-11e9-8fbb-8012d553c7e2.png">

* Run `docker-compose up -d` to update all containers (Note: Your output should show the containers as having been recreated)

<img src="https://user-images.githubusercontent.com/28552312/61485638-719e6b80-a956-11e9-9800-fc7f0f780cd6.png" alt="img" width="550"/>

## Step 3: Checking your website is up and running

* Verify you can connect via web browser to the instance

* If you get the below error after following these steps, make sure you're not trying to use https.

<img src="https://user-images.githubusercontent.com/28552312/61490595-2f7b2700-a962-11e9-9b84-f6f3d8d9f222.png" alt="img" width="550"/>

* If you get a message similar to: "The Codalab site is not currently available" then Codalab is probably still starting up. Check the `django` container logs with `docker-compose logs -f django`. The last few steps should be checking static files and running any migrations.

* !OPTIONAL!: If not restoring a specific domain or doing a test it is possible that the instance will not have the **default worker** enabled, and no compute workers will be attached. To re-enable the default worker you can simply rename or delete `docker-compose.override.yaml`. It may also be necessary to ensure the correct worker version is specified.

* Verify all services are running with `docker ps`

<img src="https://user-images.githubusercontent.com/28552312/61485701-ac080880-a956-11e9-8d88-0dcd78706036.png" alt="img" width="550"/>

* Access the logs with the command `docker-compose logs -f` (Use `docker-compose logs -f <container>` to view a specific container's logs)

<img src="https://user-images.githubusercontent.com/28552312/61485941-2a64aa80-a957-11e9-9811-b83831b20ba0.png" alt="img" width="550"/>

## Step 4: Check competitions can be created and sample submissions work

* Upload the [test competition](https://github.com/madclam/AutoDL_competition_bundle_mini/blob/master/AutoDL_competition_bundle_mini.zip) and make [sample submissions](https://github.com/madclam/AutoDL_baselines) to verify everything is working correctly. Baseline0 should work with the default CPU queue. The other baselines require a GPU queue. If your submissions get stuck, make sure you are submitting to the right queue.

* Next you have to [restore the GPU queue](https://github.com/codalab/codalab-competitions/wiki/Creating-GPU-Workers-on-Google-Cloud) and test the sample submissions that require a GPU (Baselines 1 and 2).