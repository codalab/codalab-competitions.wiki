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