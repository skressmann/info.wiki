## Docker for Mac
[Docker](https://docker.com) is software that creates containers for a server or os virtualization. Docker containers are are basically image snapshots of environments that are more consistent, faster and easier to deploy and share than traditional virtual machines (i.e. VMWare or Vagrant).
Currently there are two versions including the free [Docker CE for Mac](https://www.docker.com/docker-mac) and [Docker Enterprise Edition (EE) 2.0](https://www.docker.com/enterprise-edition).

As of today, over **450 million people** worldwide have downloaded Docker’s[open source software](http://mobyproject.org/projects/).

![Docker Community Edition](https://www.docker.com/sites/default/files/laptop-collaboration.png)


### Setup for Mac
1. Check if you have Docker installed using ```docker --version```.
2. Download [Docker CE for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac)
Tip: **Do not** use Homebrew.com to install Docker, best to use the desktop installer. Please **do use Homebrew** to install [bash-completion](https://docs.docker.com/compose/completion/) for Docker when working in Terminal.
3. Install Docker for Mac using this [docker getting started post](https://medium.freecodecamp.org/docker-quick-start-video-tutorials-1dfc575522a0) or this [docker video](https://www.youtube.com/watch?v=l4PEu8C1PTg) and [docker repo](https://github.com/BretFisher/udemy-docker-mastery) from [Bret Fisher](https://github.com/BretFisher) (Docker Captain) or [another video source](https://www.youtube.com/watch?v=T25Z4CUwYjE).
4. Test if Docker is working by running ```docker run hello-world``` or run a web server using ```docker run -d -p 80:80 --name webserver nginx```

### Resources & Training:
![Docker Workflow](https://success.docker.com/api/images/.%2Frefarch%2Fdev-pipeline%2Fimages%2Fgeneral-workflow.png)
#### Websites
1. [Docker Hub](https://hub.docker.com/) - Public and Private container registry
1. [Docker Store](https://store.docker.com/) - Containers, plugins, and Docker Editions
1. [Official Docker Resources](https://www.docker.com/products/resources) - Architectures, case studies and white papers etc.
1. [Docker Classroom](https://training.play-with-docker.com/) - Play with Docker while you learn


#### Videos
1. [Official Docker Channel](https://www.youtube.com/user/dockerrun)
1. https://www.youtube.com/watch?v=l4PEu8C1PTg
1. https://www.youtube.com/watch?v=T25Z4CUwYjE
1. https://www.youtube.com/watch?v=Se-IUjRQe2c
1. https://www.youtube.com/watch?v=pnMVuKXE14g
