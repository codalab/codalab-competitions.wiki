This section explains how to run your own Codalab instance (front-end and back-end). This allows you to customize Codalab and have full control and full privacy. We prepared for you a re-usable AWS virtual machine image (called AMI), already pre-configured, thus easier to install. You can also install Codalab from scratch on your own server. Before you venture into doing this, check "Customizing your website" in [section 2.1](https://github.com/codalab/codalab-competitions/wiki#2-organizers) of this wiki, which may suffice to customize Codalab for your needs.

#### a) RUNNING CODALAB INSTANCE
* Use a pre-setup image:
    - [AWS Image AMI with Docker/Codalab, Ubuntu](Codalab-AMI)
    - [Google Cloud Image with Docker/Codalab, Ubuntu](Google-Cloud-Image)

* (OR, if you do not want to use our AMI) [**Configure CodaLab from scratch (harder)**](Setup-Local-Competitions#user-content-get-the-source-code) -- works on Azure, Google Cloud Compute, etc. anywhere you can spin up an Ubuntu/Linux box

#### b) [Set up data storage](Storage) 

#### c) EXTRAS:
* [Enable SSL](SSL)
* [E-mail notification](E-mail-notifications)
* [Configure for single competition (disable hosting other competitions)](Customizing-your-self-hosted-instance)
* [Minio Storage (self-hosting storage)](Minio-storage)
* [Putting Codalab into Maintenance mode](Maintenance-mode)
* [Instance Admin: Setting up Scheduled VM Backups on Google Cloud](https://github.com/codalab/codalab-competitions/wiki/Setting-up-Scheduled-VM-Backups-on-Google-Cloud)
* [Instance Admin: Restoring from VM Backups on Google Cloud](https://github.com/codalab/codalab-competitions/wiki/Restoring-from-VM-Backups-on-Google-Cloud)
* [Instance Admin: Creating GPU Workers on Google Cloud](https://github.com/codalab/codalab-competitions/wiki/Creating-GPU-Workers-on-Google-Cloud)
* [Instance Admin: Setting up Static IPs on Google Cloud](https://github.com/codalab/codalab-competitions/wiki/Setting-up-Static-IPs-on-Google-Cloud)