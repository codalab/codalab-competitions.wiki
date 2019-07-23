See https://github.com/codalab/codalab-competitions/wiki/Developers-Instance-Hosts---Commands-and-Reference-Guide for common debug commands + docker container information.

# Setting up Scheduled Snapshots on Google Cloud Storage

* Start from your Google Cloud Storage Control Panel

* Open the side menu and click `snapshots` under `Compute Engines`

<img src="https://user-images.githubusercontent.com/11784999/61739376-d3f2d400-ad7b-11e9-9204-73c9be42005b.png" alt="img" width="320"/>

* Click the snapshots schedule tab

<img src="https://user-images.githubusercontent.com/28552312/61483568-ecb15300-a951-11e9-80c7-d82b3c5a907d.png" alt="img" width="400"/>

* Click the `Create Snapshot Schedule` button at the top

<img src="https://user-images.githubusercontent.com/28552312/61483891-91cc2b80-a952-11e9-9cfa-b864cf588a8a.png" alt="img" width="400"/>

* Setup the form with your preferred schedule and submit

* You should now see a new schedule in the table

<img src="https://user-images.githubusercontent.com/28552312/61483970-b6c09e80-a952-11e9-9dd9-9f9951bb1e61.png" alt="img" width="400"/>

* Open the side menu again (If it's not already) and find `Disks` under `Compute Engine`

<img src="https://user-images.githubusercontent.com/28552312/61484033-da83e480-a952-11e9-91cd-0e2ff2e6a139.png" alt="img" width="200"/>

<br>

<img src="https://user-images.githubusercontent.com/28552312/61484116-0d2ddd00-a953-11e9-8d54-b492a5c06eac.png" alt="img" width="500"/>

* Select whichever disk is in use by the instance you wish to backup

<img src="https://user-images.githubusercontent.com/28552312/61484170-3189b980-a953-11e9-89ab-04ff8d0a41e8.png" alt="img" width="500"/>

* Click Edit on the top menu

<img src="https://user-images.githubusercontent.com/28552312/61484273-6990fc80-a953-11e9-9080-f401e2740c13.png" alt="img" width="400"/>

* Select whichever schedule you would like this disk to be backed up on and save.

# Restoring from Snapshots on Google Cloud Storage

* Start from your Google Cloud Storage Control Panel, and click `VM Instances` under `Compute Engine` in the side menu

<img src="https://user-images.githubusercontent.com/28552312/61484435-d0161a80-a953-11e9-940a-e041f6be6d7f.png" alt="img" width="400"/>

* Select create new instance on the top menu

<img src="https://user-images.githubusercontent.com/28552312/61484517-f0de7000-a953-11e9-9dda-a44e4a3c7e98.png" alt="img" width="400"/>

* Configure your machine options and name. We recommend for a production level Codalab server with heavy traffic between 4-8 vCpus/Cpus and between 16-32GB of RAM.

<img src="https://user-images.githubusercontent.com/28552312/61484636-2a16e000-a954-11e9-8392-9efa55d81c32.png" alt="img" width="400"/>

* Under boot disk, select change

<img src="https://user-images.githubusercontent.com/28552312/61484689-46b31800-a954-11e9-96e0-62d1be0cbe8b.png" alt="img" width="400"/>

* Select the `snapshots` tab

<img src="https://user-images.githubusercontent.com/28552312/61484739-63e7e680-a954-11e9-8dce-8f5fbe698ccb.png" alt="img" width="400"/>

* Select the snapshot you wish to restore from. They will display the date they were created here as well.

<img src="https://user-images.githubusercontent.com/11784999/61739200-81191c80-ad7b-11e9-87a0-456351d61c09.png" alt="img" width="500"/>

* Ensure the disk size and type is correct and submit the form. Note: We recommend at least 50+ gb of disk space.

<img src="https://user-images.githubusercontent.com/28552312/61484883-a8738200-a954-11e9-9ebb-dc60acacf9a2.png" alt="img" width="400"/>

* Under firewall configuration, enable HTTP/HTTPS traffic

<img src="https://user-images.githubusercontent.com/28552312/61484958-d8228a00-a954-11e9-8182-eadae21efc94.png" alt="img" width="400"/>

* Submit the form and create your new instance from a snapshot backup.

* SSH into the instance via the SSH button from the instances menu

<img src="https://user-images.githubusercontent.com/11784999/61739339-c2a9c780-ad7b-11e9-9f46-c8472baeb848.png" alt="img" width="700"/>

* Change directory to the Ubuntu user's `codalab-competitions` directory. (Note if you SSH in under the user `Ubuntu` it's in the same directory as you will be)

<img src="https://user-images.githubusercontent.com/28552312/61485163-4bc49700-a955-11e9-9289-e850b8c55ae0.png" alt="img" width="550"/>

* !OPTIONAL!
* If the DNS is not yet configured to point to the instance IP (Ex: autodl.lri.fr is not pointing to the new IP) then you need to edit the Docker environment configuration file for the project if you would like to use it in the mean time. (.env) Sudo is not needed if SSH'ed in as Ubuntu. (To do that you need an editor, if you hate vim, run `sudo apt install emacs` to get emacs).

<img src="https://user-images.githubusercontent.com/28552312/61485333-b8d82c80-a955-11e9-916b-e02b7e86736c.png" alt="img" width="550"/>

* Change all references of your domain name, to the instance IP. The most important setting is `CADDY_DOMAIN` as this is what Caddy will try to serve. If the DNS/IP it's trying to serve doesn't match the IP it's being served from it will not work. You will see a message like `autodl.lri.fr is not served from this instance`. Make sure if using an IP to append `:80` on the end to specify not to use SSL. Otherwise you will receive an SSL error as it will try to run with SSL enabled, but not be able to retrieve a certificate.

<img src="https://user-images.githubusercontent.com/28552312/61485511-33a14780-a956-11e9-97b5-edd4e7636cb5.png" alt="img" width="550"/>

* Run `docker-compose up -d` to update all containers (Note: Your output should show the containers as having been recreated)

<img src="https://user-images.githubusercontent.com/28552312/61485638-719e6b80-a956-11e9-9800-fc7f0f780cd6.png" alt="img" width="550"/>

* Verify you can connect via web browser to the instance

* If you get the below error after following these steps, make sure you're not trying to use https.

<img src="https://user-images.githubusercontent.com/28552312/61490595-2f7b2700-a962-11e9-9b84-f6f3d8d9f222.png" alt="img" width="550"/>

* If you get a message similar to: "The Codalab site is not currently available" then Codalab is probably still starting up. Check the `django` container logs with `docker-compose logs -f django`. The last few steps should be checking static files and running any migrations.

*OPTIONAL: If not restoring a specific domain or doing a test it is very likely the instance will not have the default worker enabled, and no compute workers will be attached. To re-enable the default worker you can simply rename or delete `docker-compose.override.yaml`. It may also be necessary to ensure the correct worker version is specified.

* Verify all services are running with `docker ps`

<img src="https://user-images.githubusercontent.com/28552312/61485701-ac080880-a956-11e9-8d88-0dcd78706036.png" alt="img" width="550"/>

* Access the logs with the command `docker-compose logs -f` (Use `docker-compose logs -f <container>` to view a specific container's logs)

<img src="https://user-images.githubusercontent.com/28552312/61485941-2a64aa80-a957-11e9-9811-b83831b20ba0.png" alt="img" width="550"/>

* Upload test competitions + submissions and verify everything is working correctly. If your submissions get stuck, make sure you're submitting to the default queue.

