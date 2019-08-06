# Associating Static IPs on Google Cloud Platform

- Start from your Google Cloud Storage Control Panel, and click `VM Instances` under `Compute Engine` in the side menu

![image](https://user-images.githubusercontent.com/28552312/62575588-e4ad4a80-b84f-11e9-8c31-79a951b54f01.png)

- Select whichever VM you would like to associate a static IP with

![image](https://user-images.githubusercontent.com/28552312/62575629-ff7fbf00-b84f-11e9-9729-71d932e5b7ef.png)

- Click Edit on the top menu bar

![image](https://user-images.githubusercontent.com/28552312/62575651-11616200-b850-11e9-83ff-580e3ba11f02.png)

- Scroll down and select `Network Interface`

![image](https://user-images.githubusercontent.com/28552312/62575702-30f88a80-b850-11e9-889d-7b61a1ca9ef5.png)

- Under external IP, select create new IP address

![image](https://user-images.githubusercontent.com/28552312/62575756-508fb300-b850-11e9-90a4-ca805a76bc0f.png)

- Fill out and submit the modal form with the name/description for the static IP and network options:

![image](https://user-images.githubusercontent.com/28552312/62575814-70bf7200-b850-11e9-9dc3-4a7688a0e4d6.png)

- Make sure to click done on the `Network Interface` dialogue well

![image](https://user-images.githubusercontent.com/28552312/62575926-a1071080-b850-11e9-87f0-99ccd27f3d54.png)

- Save your instance. It should now have a static IP associated. To change back to a dynamic/ephemeral IP, go through the same steps, but under network interface choose `ephemeral ip` instead of `create new ip address`.

![image](https://user-images.githubusercontent.com/28552312/62576058-edeae700-b850-11e9-885c-c887ce425574.png)