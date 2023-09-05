## Documentation

CodaLab Competitions is a powerful open source framework for **running competitions** that involve result or code submission.  You can either **participate** in an existing competition or **host** a new competition. Most competitions hosted on CodaLab are **machine learning** (data science) competitions, but CodaLab is NOT limited to this application domain. It can accommodate any problem for which a solution can be provided in the form of a zip archive containing a number of files to be evaluated quantitatively by a scoring program (provided by the organizers). The scoring program must return a numeric score, which is displayed on a leaderboard where the performances of participants are compared.

To see CodaLab Competition's in action, visit [codalab.lisn.fr](https://codalab.lisn.fr/).

#### Table of contents
1. [Participants](#1-participants)
1. [Organizers](#2-organizers)
1. [Developers and administrators](#3-developers-and-administrators)
1. [How you can contribute](#4-how-you-can-contribute)
1. [How to contact us](#5-how-to-contact-us)

## 1. Participants

* [User Settings](https://github.com/codalab/codalab-competitions/wiki/User-Profile-Settings)
* [List of Current Competitions](https://codalab.lisn.upsaclay.fr/competitions/)
* [Participating in a Competition](User_Participating-in-a-Competition)
* [Joining a Team](User_Teams)
* [Frequently Asked Questions (FAQ)](https://github.com/codalab/codalab-competitions/wiki/Project_CodaLab_FAQ)

## 2. Organizers
### 2.1. Organizers using the public CodaLab instance

The public instance of CodaLab may be used to organize research or education competitions within the limits of our hosting capabilities. For **code submission** competitions, please [contact us](mailto:info@codalab.org): you may have to supplement CodaLab with additional computer workers.
* [How to create your first competition on CodaLab](https://github.com/codalab/codalab-competitions/wiki/Create-your-first-competition)
* [What does it take to organize a competition?](http://www.chalearn.org/tips.html) (ChaLearn tips)
* **[Complete organizer guide](https://github.com/codalab/codalab-competitions/wiki/Organizer-guide)**, in which you'll learn how to build a competition bundle, write a scoring program, use Docker and more. Everything you need to organize your own competition!

### 2.2. Organizers providing custom "compute workers" 
If your competition needs extra computational power, you can easily add to the backend of the public CodaLab instance your own server(s) to process participant submissions.
* [Understanding the CodaLab architecture](Understanding-the-Codalab-Architecture)
* **[Using your own compute workers](User_Using-your-own-compute-workers)**
* [Protocol for testing queues](Dev_test_queue)
* [Administering compute workers using Fabric](Administering-compute-workers-using-Fabric)

### 2.3. Organizers who want to run their own instance
This section explains how to run your own CodaLab instance (front-end and back-end). This allows you to customize CodaLab and have full control and full privacy. We prepared for you a re-usable AWS virtual machine image (called AMI), already pre-configured, thus easier to install. You can also install CodaLab from scratch on your own server. Before you venture into doing this, check "Customizing your website" in section 2.1 and the previous section, which may suffice to customize CodaLab for your needs.

* **[Guide: deploying your own instance](https://github.com/codalab/codalab-competitions/wiki/Deploying-your-own-instance)**

## 3. Developers and administrators
Developers should first go through section 2.3.
* [Administrator procedures](Dev_Administrator-Procedures) (get admin privileges, erase or rename user, etc.)
* [API Reference](https://codalab.lisn.fr/api/docs)
* [Developer Guidelines](Dev_Developer-Guidelines) 
* [Instance debugging & testing](https://github.com/codalab/codalab-competitions/wiki/Instance-Hosts-Commands-and-Debugging)
* [Executing jobs](Dev_Executing-jobs-on-Windows-and-Linux) 
* [Configure CodaLab to work with Visual Studio](Dev_Configure-CodaLab-Visual-Studio) 
* [Configure settings](Dev_Settings-and-Configuration)
* [Groups and Permissions](Dev_Groups-and-permissions-discussion) 
* [Database migration](Dev_Database-Migrations) 
* [Code checker](Dev_Code-checkers)
* [Developer reference manual](http://codalab-competitions.readthedocs.io/en/1871-add-debug-to-docs/1.%20Setup%20Guide%20-%20Docker/) (work in progress)
* [Production Server Settings (disable default worker, backup database)](Production-Server-Settings)
* [Disaster recovery instructions](Disaster-recovery-instructions) (production server)
* [RabbitMQ upgrade](rabbitmq-upgrade)

## 4. How you can contribute

- Use [CodaLab Competitions](https://codalab.lisn.fr/) by either participating in a competition or hosting a new competition.
- Find a bug? Got a feature request? Submit a [GitHub issue](https://github.com/codalab/codalab/issues?state=open). Follow the [Process for Bugs and Issues](Dev_Issue-tracking).
- [P1 issues](https://github.com/codalab/codalab-competitions/issues?q=is%3Aissue+is%3Aopen+label%3AP1) are the most important ones.
- Submit pull requests on GitHub to implement new features or fix bugs.  Follow the [Developer Guidelines](Dev_Developer-Guidelines).
- Improve this documentation. 
Follow [these instructions](http://mikehadlow.blogspot.com/2014/03/how-to-add-images-to-github-wiki.html) to add images.
- Let others know about CodaLab!

## 5. How to contact us
- The preferred way is via posting a [GitHub issue](https://github.com/codalab/codalab/issues?state=open). See [instructions](Dev_Issue-tracking).
- In case of emergency, [contact us](mailto:info@codalab.org) directly.
- If you wish to get in touch with the community, you can use the [Google Groups](https://groups.google.com/g/codalab-competitions).
