CodaLab always runs submissions inside Docker environments. This page is a cheat sheet for users (participants or organizers) who want to run their code in their own docker. If you are an organizer, you can specify your new docker as a [competition property](Organizer_Codalab-competition-YAML-definition-language) in the competition YAML file or the editor.

Imagine that you want to change/modify the version of Python Codalab competition used by default `codalab/default`, which points right now to [docker-codalab-legacy-worker](https://github.com/codalab/docker-codalab-legacy-worker) a.k.a. `codalab/codalab-legacy`.

## Interactive modification
One way to modify the default docker is to:
1) [Install docker](Installing-Docker). Create a repo e.g. myrepo/codalab
2) At the prompt, type: `docker run -itd -u root codalab/codalab-legacy:py37 /bin/bash`
3) Use `docker ps` to find running container id.
3) Now run `docker  exec -it -u root 78e82f680994 bash`
4) The prompt will look like `root@78e82f680994$`, make a note of the container ID e.g. `78e82f680994`. 
5) Install anything you want at the docker container shell
6) Exit the shell with `exit`
7) `docker commit 78e82f680994 myrepo/codalab:legacy` (replace `legacy` by another name or a version number)
8) `docker login`
8) `docker push myrepo/codalab:legacy`

## Dockerfile

Another way to modify the default docker is to:
1) [Install docker](Installing-Docker). Create a repo e.g. myrepo/codalab
2) Folk or download [docker-codalab-legacy-worker](https://github.com/codalab/docker-codalab-legacy-worker) from Github.
3) Put the docker image in a new directory and modify Dockerfile:
```
mkdir codalab
cp /path/to/docker-codalab-legacy-worker/Dockerfile codalab/Dockerfile
cd codalab 
vim Dockerfile
```

4) Build docker:
`docker build -t myrepo/codalab:legacy .
`
Be sure to run the docker build command from within the directory that contains the Dockerfile. 

5) Push your image to the repo:
`docker push myrepo/codalab:legacy`

## Setup your own Docker image in your competition

Once your Docker image is ready, you can set it up in your competition, either by:

* Specify the Docker Hub ID of your image inside the `competition.yaml` file before uploading your bundle:
```yaml
competition_docker_image: myrepo/codalab:legacy
```

* Use the "EDIT" menu of your already created competition, and put the Docker Hub ID of your image in the following field:
![competition_docker_image_field](https://user-images.githubusercontent.com/11784999/111654462-11d22500-8809-11eb-9b68-dd23371679d5.png)


## Default docker image

If no docker image is specified, submissions are run in `codalab/codalab-legacy:py37` the default docker, [which can be found on Github](https://github.com/codalab/docker-codalab-legacy-worker).    
**2022 Warning:** [the default docker has been updated, old competitions may be affected](https://groups.google.com/g/codalab-competitions/c/ePhMJKpcDFM/m/NhAXbyNwBgAJ).

_CREDITS: This page is inspired by this [cheat sheet](https://support.dominodatalab.com/hc/en-us/articles/207051176-Modifying-Docker-Images-Directly)._







