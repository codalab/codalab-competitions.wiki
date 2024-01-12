# Frequently Asked Questions

### What is CodaLab competitions?
CodaLab competitions is a web-based interactive computing environment that allows researchers to share and interact with code, data, and experiments in the context of online competitions. CodaLab is free and open-source (you can get the source code on [Github](https://github.com/codalab/codalab)). We run a free public instance: [https://competitions.codalab.org/](https://competitions.codalab.org/).

### Who is CodaLab competitions for?
CodaLab competitions is aimed at researchers, scientists, and other professionals who want to further technology in their fields by hosting and/or participating in algorithm competitions.

### What is a competition?
A competition consists of data for training and evaluating algorithms, and a program to evaluate participant results. CodaLab competitions provide an opportunity for researchers, developers and algorithmists to create solutions for problems across a wide range of domains, and advance the state of the art for their respective areas of interest.

### Do I need permission to organize a competition with Codalab?
No. Anybody can use the public instance of Codalab competitions for free, as long as he/she agrees with the 
[Terms and conditions](https://github.com/codalab/codalab-competitions/wiki/Privacy). However, if you run a large competition with code submission, we advise you to first [contact us](mailto:info@codalab.org). 
To find out how to host your own competition, go to the [competition help page](https://github.com/codalab/codalab-competitions/wiki).

### Which technologies does CodaLab competitions use?
The CodaLab platform is built using [Python](http://python.org/), [Django](https://www.djangoproject.com/) and [Foundation](http://foundation.zurb.com/).

### Can CodaLab competitions be privately hosted?
Yes, you can host your own CodaLab instance on a private or hosted server (e.g. Azure or AWS). Some customization is possible as well. For more information, see [Hosting your own instance](https://github.com/codalab/codalab-competitions/wiki/Hosting-your-own-instance). However, most competition organizers do NOT need to run their own instance. If you run a computationally demanding competition, you can hook up your own compute workers in the backend very easily. See [Using your own compute workers](https://github.com/codalab/codalab-competitions/wiki/User_Using-your-own-compute-workers).

### How can I find out about all competitions organized with Codalab?
To see a current list of competitions hosted on the public instance of Codalab competitions, go to the [competitions page](http://competitions.codalab.org/competitions/). Currently there is no way of tracking competitions hosted on private instances, but this will come with version 2.

### How does Codalab use dockers?
When you submit code to the Codalab platform, your code is executed inside a docker container. This environment can be exactly reproduced on your local machine by downloading the corresponding docker image. The Codalab docker environment contains a large number of pre-loaded programs, such as Python. You can download or folk the default image [docker-codalab-legacy-worker](https://github.com/codalab/docker-codalab-legacy-worker) or get it from docker hub:[codalab/codalab-legacy](https://hub.docker.com/r/codalab/codalab-legacy/).
If you are new to docker, [follow these instructions](https://docs.docker.com/get-started/) to install docker. You can quickly get up and running by following the [cheat sheet](User_Docker). If you are an organizer, you can specify your new docker as a [competition property](Organizer_Codalab-competition-YAML-definition-language) in the competition YAML file or the editor. [Contact us](mailto:info@codalab.org) if you need participants to specify their own docker.

### What about robot policy, reckless, or malicious behavior?
Codalab does not forbid the use of robots (bots) to access the website, provided that it is not done with malicious intentions to disturb the normal use and jam the system. A user who abuses their rights by knowingly, maliciously, or recklessly jamming the system, causing the system to crash, causing loss of data, or gaining access to unauthorized data, will be banned from accessing all Codalab services.


