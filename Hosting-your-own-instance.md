# Hosting your own instance

*Note: this section will be flushed out in the future. We're still refining our server provisioning to be more streamlined, i.e. one click deployments to your own instance!*

### Customizing your instance

Go to http://your-instance.com/customizer/

![image](https://user-images.githubusercontent.com/2185159/30397787-df5bc6c2-9882-11e7-9591-26728e8018e9.png)

You'll be able to set the desired logo and "single competition" to view on your instance.

### Single competition mode via settings

To enable single competition mode set the `SINGLE_COMPETITION_VIEW_PK` environment variable. Set this to the Primary Key (ID) of the competition you'd like to use. You can grab the ID from the URL of the competition. For example, when you go to your competition the url may be `http://localhost:8000/competitions/20` so in this case `20` is the PK of the competition.

In the case below, the PK is `1371`
![image](https://cloud.githubusercontent.com/assets/2185159/22850595/1396de92-efc1-11e6-9c00-1c765bf5d03a.png)

So you'd do something like

```export SINGLE_COMPETITION_VIEW_PK=1371```