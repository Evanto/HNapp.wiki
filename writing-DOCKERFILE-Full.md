# Writing Dockerfile

### Prerequisites
* Ubuntu
* Docker


Our ready Dockerfile: 
```
# getting base image from DockerHub
# take the node image from dockerhub as a base image to build our container on
FROM node:alpine

# sets the working directory, if it doesn't exist creates it. 
# So here we create the /app directory and set it as the working directory - in one step. 
# people write RUN mkdir /app before this line to create the directory first, but that's not necessary. 
WORKDIR /app

# copy package.json from current local directory to the working directory of our container 
COPY package.json /app
# installs Yarn - package manager for JS
RUN yarn install 

# copy contents of the current directory to the working directory of our container
COPY . /app

# Bundles the app into static files for production
RUN yarn build

# FYI that 
EXPOSE 3000
# command launched by default once the image is up. yarn start starts the webserver
CMD yarn start 
```

## Docker Directives Used in This Dockerfile

FROM Set the base-image for the new image that you're going to create from your Dockerfile. FROM must be located at the top of Dockerfile. It will initialize the building stage.

WORKDIR Sets the default working directory of your Docker image. If it doesn't exist, it creates it first. 

COPY adds files from your Docker client’s current directory.

RUN Runs specified command(s) during the build process. Each RUN creates a new layer on top of the current image.

EXPOSE Exposes ports. The default protocol is TCP, but can also be UDP.

CMD Defines the default command to be executed once your container is up. Dockerfile must have only one CMD. 


## 1. Create Dockerfile
Create a new empty file named Dockerfile without extension and open it in any code editor of your choice: 
```
touch Dockerfile
```
I'll use Sublime, it will create a file and open it automatically in one step: 
```
subl Dockerfile
```
## 2. Add Base Image

First, we need to define the base image that we're going to build our image on. Since we have a JS app, we'll use the node image from Docker Hub. We'll take the [node alpine container](https://hub.docker.com/r/mhart/alpine-node/) - a minimal Node.js built on Alpine Linux, which is much lighter than the node one. 

```
node:alpine
```

## 3. Create and Set Working Directory 

Next, we create a working directory, let's call it "app", that will hold application code inside the Docker image, and set it as a working directory. WORKDIR directive does this in one step:   

```
WORKDIR /app
``` 
Here we told Docker to:
1. create a working directory named "app" if it doesn't exist
2. set it as a working directory to execute further commands from. 

People often write `RUN mkdir /app` directive before this line to create the directory, but that's not necessary.

## 4. Install Dependencies and Copy the Rest of Your App

Flatris app requires Node.js, Yarn package manager for JS, and project dependencies. Our base image `node:alpine` comes with Node.js and Yarn already installed. So all we need is to copy the contents of our app directory into the working directory of the Docker image and install dependencies with Yarn. 

Just adding COPY directive to move the whole app directory and RUN to install dependencies is not a good idea here. The best practice for projects that require dependencies is to split installing them and moving the rest of the app. This approach allows to leverage Docker caching for installing dependencies. 
```
COPY package.json /app
RUN yarn install 
COPY . /app
```
Here we: 
1. Copy the dependency file (for Node.js it's `package.json`) separately from the rest of the app 
2. Install dependencies with the `yarn install` command of Yarn package manager 
3. Copy the rest of the app to the image's working directory "app"

This way installing dependencies will get cached in Docker and won't run each time you make changes to the source code of your app and rerun the container. It helps to optimize and speed up the building process.   
 
## 5. Build the App for Production

Run the command that will bundle the app into static files to the build folder for production: 
```
RUN yarn build
```

## List Exposed Ports

It's nice to inform readers of a Dockerfile about all exposed ports. In this case, we have only one port exposed. This line tells that port 3000 will be exposed to the outside once the container is launched: 

```
EXPOSE 3000
```
# Build Docker Image and Run Container

## Build Docker Image from Dockerfile 
You build an image from Dockerfile using `docker build` command with options. It's a good idea to name your images as it makes it easier to identify and use them further. Here we use the `-t` flag and provide a name `flatris` after it to build an image and name it "flatris": 
```
docker build . -t flatris
```

Make sure that your image was successfully created: 
```
docker images
```
Output: 
```
eve@private-199:~/Develop/flatris$ docker images
REPOSITORY                        TAG                   IMAGE ID            CREATED             SIZE
flatris                           latest                635288eaf026        5 minutes ago       813MB
<none>                            <none>                b566dd3a005d        20 minutes ago      813MB
<none>                            <none>                c847ef43f302        2 hours ago         807MB

```
## Run Docker Container Based on Your Image

Run a container from the image you've just built from Dockerfile. You do it with the `docker run` command with options, and you must explicitly tell Docker how to map the port that your app will be available at. 

```
docker run . -it --rm -p 3000:3000 flatris
```
In this case, Docker will map port 3000 of your host machine to port 3000 in the Docker container. We map the port with the `-p 3000:3000` option, and the app will be available at [http://localhost:3000/](http://localhost:3000/) once the container is up. 


The -it flag makes a container start in an interactive mode that allows you to interact with /bin/bash - have a bash session inside the container. It takes you inside the Docker container. 

Output: 
```
eve@private-199:~/Develop/flatris$ docker run -it --rm -p 3000:3000 635288eaf026 
yarn run v1.22.4
$ babel-node server/start-prod.js
Firebase not configured
> Ready on http://localhost:3000

```

Check that your container launched successfully and mapped ports correctly (lists all running containers): 
```
docker ps
```

Output: 
```
eve@private-199:~/Develop/flatris$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
362772d0d584        flatris        "docker-entrypoint.s…"   3 minutes ago       Up 3 minutes        0.0.0.0:3000->3000/tcp   zealous_montalcini

```

## Managing Containers

Stop a container: 
```
docker stop <your container id or name>
```
List all containers, including stopped ones: 
```
docker ps -a
```
To download base image locally from Docker Hub: 
```
docker pull node
```
Where `node` is the image name. 
To remove an image: 
```
docker rmi node
```
To quit running container session and get back to your host:
```
exit
```

#### Links
* [Learn to build and deploy your distributed applications easily to the cloud with Docker](https://docker-curriculum.com/)
* [How to Install Docker and Run Docker Containers in Ubuntu](https://www.tecmint.com/install-docker-and-run-docker-containers-in-ubuntu/)
* [Dockerizing a Node.js web app !!!](https://nodejs.org/de/docs/guides/nodejs-docker-webapp/)
* [How to Dockerize a Node.js application](https://buddy.works/guides/how-dockerize-node-application)
* [Node.js Application with Docker - Quickstart](https://www.digitalocean.com/community/tutorials/how-to-build-a-node-js-application-with-docker-quickstart)
* [Let’s Dockerize a Nodejs Express API](https://itnext.io/lets-dockerize-a-nodejs-express-api-22700b4105e4)
* [Dockerizing a Node.js Web Application - with CI/CD Pipeline!!!!](https://semaphoreci.com/community/tutorials/dockerizing-a-node-js-web-application)
* [Методики уменьшения размеров образов Docker](https://habr.com/ru/company/ruvds/blog/485650/)
* [Node.js Docker Tutorial – Know How to Use Node with Docker 2020](https://www.edureka.co/blog/node-js-docker-tutorial/)
* [How To Use Docker Run Command With Examples](https://phoenixnap.com/kb/docker-run-command-with-examples)
* [Slimming Down Your Docker Images](https://towardsdatascience.com/slimming-down-your-docker-images-275f0ca9337e)
* [Dockerize your JavaScript web applications efficiently 2020](https://graphaware.com/javascript/2020/03/12/dockerize-javascript-web-apps.html)

Other Links

* [Best practices for writing Dockerfiles - From Docker](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
* [Dockerfile reference - From Docker](https://docs.docker.com/engine/reference/builder/)
* [Best practices for writing Dockerfiles](https://dker.ru/docs/docker-engine/user-guide/work-with-images/best-practices-for-writing-dockerfiles/)
* [What is Dockerfile | How to create and build Dockerfile | Dockerfile Basic Commands](https://www.youtube.com/watch?v=LQjaJINkQXY)
* [How to Build Docker Images with Dockerfile](https://linuxize.com/post/how-to-build-docker-images-with-dockerfile/)
* [How to create Docker Images with a Dockerfile on Ubuntu](https://www.howtoforge.com/tutorial/how-to-create-docker-images-with-dockerfile)
* [Докер туториал](https://badcode.ru/docker-tutorial-dlia-novichkov-rassmatrivaiem-docker-tak-iesli-by-on-byl-ighrovoi-pristavkoi/#how_install_docker)
* [КАК РАБОТАТЬ С DOCKERFILE?](https://wiki.merionet.ru/servernye-resheniya/9/kak-rabotat-s-dockerfile/)
* [Docker: Image vs Container – What is What? – The Main Difference](https://www.shellhacks.com/docker-image-vs-container/)
* [Изучаем Docker, часть 4: уменьшение размеров образов и ускорение их сборки](https://habr.com/ru/company/ruvds/blog/440658/)
* [Изучаем Docker, часть 3: файлы Dockerfile](https://habr.com/ru/company/ruvds/blog/439980/)
* [Оптимизация образов Docker](https://habr.com/ru/post/234829/)
* [Intro Guide to Dockerfile Best Practices](https://www.docker.com/blog/intro-guide-to-dockerfile-best-practices/)
* [Docker RUN vs CMD vs ENTRYPOINT (2016)](https://goinbigdata.com/docker-run-vs-cmd-vs-entrypoint/)
* [Используем Docker для разработки и развертывания React-приложений. Часть 1. !!!!](https://rysaev.dev/react-ci-cd-1/)
* [How to use Docker run to run Docker containers in a simple way !!](https://pandorafms.com/blog/docker-run/)

Links on Docker Installation

* [How to install Docker on Ubuntu 18.04 LTS](https://serverspace.io/support/help/how-to-install-docker-on-ubuntu-18-04-lts/)