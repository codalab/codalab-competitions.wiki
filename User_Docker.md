This page is a cheat sheet for users (participants or organizers) who want to run their code in their own docker. If you are an organizer, you can specify your new docker as a [competition property](Organizer_Codalab-competition-YAML-definition-language) in the competition YAML file or the editor. [Contact us](mailto:info@codalab.org) if you need participants to specify their own docker.

Imagine that you want to change/modify the version of Python Codalab competition used by default `codalab/default`, which points right now to [docker-codalab-legacy-worker](https://github.com/codalab/docker-codalab-legacy-worker) a.k.a. `codalab/codalab-legacy`.

### Interactive modification
One way to modify the default docker is to:
1) [Install docker](Installing-Docker). Create a repo e.g. myrepo/codalab
2) At the prompt, type: `docker run -itd -u root codalab/codalab-legacy /bin/bash`
3) Use `docker ps` to find running container id.
3) Now run `docker  exec -it -u root 78e82f680994 bash`
4) The prompt will look like `root@78e82f680994$`, make a note of the container ID e.g. `78e82f680994`. 
5) Install anything you want at the docker container shell
6) Exit the shell with `exit`
7) `docker commit 78e82f680994 myrepo/codalab:legacy` (replace `legacy` by another name or a version number)
8) `docker login`
8) `docker push myrepo/codalab:legacy`

### Dockerfile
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

CREDITS: This page is inspired by this [cheat sheet](https://support.dominodatalab.com/hc/en-us/articles/207051176-Modifying-Docker-Images-Directly).







