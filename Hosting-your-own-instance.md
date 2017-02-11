# Hosting your own instance

*Note: this section will be flushed out in the future. We're still refining our server provisioning to be more streamlined, i.e. one click deployments to your own instance!*

### Single competition mode

To enable single competition mode set the `SINGLE_COMPETITION_VIEW_PK` environment variable. Set this to the Primary Key (ID) of the competition you'd like to use. You can grab the ID from the URL of the competition. For example, when you go to your competition the url may be `http://localhost:8000/competitions/20` so in this case `20` is the PK of the competition.

In the case below, the PK is `1371`
![image](https://cloud.githubusercontent.com/assets/2185159/22850595/1396de92-efc1-11e6-9c00-1c765bf5d03a.png)

So you'd do something like

```export SINGLE_COMPETITION_VIEW_PK=1371```