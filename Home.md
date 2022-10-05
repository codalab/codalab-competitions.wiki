# User manual

CodaLab Competitions is a powerful open source framework for **running competitions** that involve result or code submission.  You can either **participate** in an existing competition or **host** a new competition. Most competitions hosted on Codalab are **machine learning** (data science) competitions, but Codalab is NOT limited to this application domain. It can accommodate any problem for which a solution can be provided in the form of a zip archive containing a number of files to be evaluated quantitatively by a scoring program (provided by the organizers). The scoring program must return a numeric score, which is displayed on a leaderboard where the performances of participants are compared.

Release notes v1.5:
- **Participants:** can join competition-specific teams.
- **Organizers:** can enable/monitor competition-specific teams; can run competitions in their own docker; can launch their own compute workers (to process participants' submissions) without needing to run their own Codalab instance; can provide an ingestion program to receive/parse participants' submissions; can dump their competition bundle (to save changes made with the editor); can run their own instance in "single competition mode".
- **Developers:** can run Codalab in dockers.
- **Default docker:** if not special docker is specified, submissions are run in `codalab/codalab-legacy` the default docker, [which can be found on Github](https://github.com/codalab/docker-codalab-legacy-worker).    
**2022 Warning:** [the default docker has been updated, old competitions may be affected](https://groups.google.com/g/codalab-competitions/c/ePhMJKpcDFM/m/NhAXbyNwBgAJ).

**Robot policy, reckless, or malicious behavior:**
Codalab does not forbid the use of robots (bots) to access the website, provided that it is not done with malicious intentions to disturb the normal use and jam the system. A user who abuses their rights by knowingly, maliciously, or recklessly jamming the system, causing the system to crash, causing loss of data, or gaining access to unauthorized data, will be banned from accessing all Codalab services.

## 1) Participants

* [User Settings](https://github.com/codalab/codalab-competitions/wiki/User-Profile-Settings)
* [List of Current Competitions](https://competitions.codalab.org/competitions)
* [Participating in a Competition](User_Participating-in-a-Competition)
* [Joining a Team](User_Teams)
* [Frequently Asked Questions (FAQ)](https://github.com/codalab/codalab-competitions/wiki/Project_CodaLab_FAQ)

## 2) Organizers
### 2.1) Organizers using the public Codalab instance

The public instance of Codalab may be used to organize research or education competitions within the limits of our hosting capabilities. For **code submission** competitions, please [contact us](mailto:info@codalab.org): you may have to supplement Codalab with additional computer workers.
* [How to create your first competition on Codalab](https://towardsdatascience.com/how-to-create-a-competition-on-codalab-85d69580f9c8) (Quick hands-on guide)
* [What does it take to organize a competition?](http://www.chalearn.org/tips.html) (ChaLearn tips)
* [ChaLab Wizard](https://chalab.lri.fr/). For standard users only needing 2-phase competitions with results or code submission, and a single "metric", [see instructions](https://github.com/codalab/chalab/wiki). 
* [Codalab competition roadmap](User_Competition-Roadmap). For advanced users desiring more flexibility, Codalab competition bundles allow arbitrary number of phases and metrics, use of customized ingestion and scoring programs, and more... 
   * [Sample Competitions](https://github.com/codalab/codalab-competitions/wiki/Sample-Competitions) 
   * [Building a Competition Bundle](User_Building-a-Competition-Bundle)
   * [Building an Ingestion Program](https://github.com/codalab/codalab-competitions/wiki/User_Building-an-Ingestion-Program-for-a-Competition) 
   * [Building a Scoring Program](User_Building-a-Scoring-Program-for-a-Competition)
   * [All competition features](Organizer_Codalab-competition-YAML-definition-language) in the YAML configuration file and the editor.
   * [Running a Competition](User_Running-a-Competition).
   * [Configuring the leaderboard](Organizer_Leaderboard)
* Enabling...
   1. [Large datasets](User_Dataset-Management) and hot changes of data and code during competitions.
   1. [Forum](Organizer_Forum)
   1. [Teams](https://github.com/codalab/codalab-competitions/wiki/Organizer_Teams)
   1. [Leaderboard features](Organizer_Leaderboard) and public submissions.
   1. [Automatic code forward](https://github.com/codalab/codalab-competitions/wiki/User_Enable-Auto-Submit-Phase-Migration): The last submission of one phase becomes the first one of the next phase.
   1. [Dockers](User_Docker): Run your competition in a specific docker.
   1. [Audit trail](User_Tracking-Competition-History)
   1. [Coopetitions](Coopetition)
   1. [Chagrade Features](https://github.com/codalab/codalab-competitions/wiki/Chagrade-Features)
* [Contacting your participants](User_Notifications)
* Accessing Codalab from your own website with [Codalab REST API](User_CompetitionAPI)

### 2.2) Organizers providing custom "compute workers" 
If your competition needs extra computational power, you can easily add to the backend of the public Codalab instance your own server(s) to process participant submissions.
* [Understanding the Codalab architecture](Understanding-the-Codalab-Architecture)
* [Using your own compute workers](User_Using-your-own-compute-workers)
* [Protocol for testing queues](Dev_test_queue)
* [Administering compute workers using Fabric](Administering-compute-workers-using-Fabric)

### 2.3) Organizers who want to run their own instance
This section explains how to run your own Codalab instance (front-end and back-end). This allows you to customize Codalab and have full control and full privacy. We prepared for you a re-usable AWS virtual machine image (called AMI), already pre-configured, thus easier to install. You can also install Codalab from scratch on your own server. Before you venture into doing this, check "Customizing your website" in section 2.1 and the previous section, which may suffice to customize Codalab for your needs.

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

## 3) Developers and administrators
Developers should first go through section 2.3.
* [Administrator procedures](Dev_Administrator-Procedures) 
* [Developer Guidelines](Dev_Developer-Guidelines) 
* [Instance debugging & testing](https://github.com/codalab/codalab-competitions/wiki/Instance-Hosts-Commands-and-Debugging)
* [Executing jobs](Dev_Executing-jobs-on-Windows-and-Linux) 
* [Configure CodaLab to work with Visual Studio](Dev_Configure-CodaLab-Visual-Studio) 
* [Configure settings](Dev_Settings-and-Configuration)
* [Groups and Permissions](Dev_Groups-and-permissions-discussion) 
* [Database migration](Dev_Database-Migrations) 
* [Code checker](Dev_Code-checkers)
* [Developer reference manual](http://codalab-competitions.readthedocs.io/en/1871-add-debug-to-docs/1.%20Setup%20Guide%20-%20Docker/): work in progress, will be ready for v2.
* [Production Server Settings (disable default worker, backup database)](Production-Server-Settings)
* [Disaster recovery instructions](Disaster-recovery-instructions) [Production server]

## 4) How you can contribute

* Use [CodaLab Competitions](https://competitions.codalab.org) by either participating in a competition or hosting a new competition.
- Find a bug? Got a feature request? Submit a [GitHub issue](https://github.com/codalab/codalab/issues?state=open). Follow the [Process for Bugs and Issues](Dev_Issue-tracking).
- Submit pull requests on GitHub to implement new features or fix bugs.  Follow the [Developer Guidelines](Dev_Developer-Guidelines).
- Improve this documentation. 
Follow [these instructions](http://mikehadlow.blogspot.com/2014/03/how-to-add-images-to-github-wiki.html) to add images.
- Let others know about CodaLab!

## 5) How to contact us
- The preferred way is via posting a [GitHub issue](https://github.com/codalab/codalab/issues?state=open). See [instructions](Dev_Issue-tracking).
- In case of emergency, [contact us](mailto:info@codalab.org) directly.

## 6) Self-debugging
- [Compute workers](Compute-Workers)

## 7) Codalab v2
- [Migrating v1.5 competitions to Codalab v2](v2-migration)