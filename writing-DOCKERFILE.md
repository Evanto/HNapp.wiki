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

Flatris app requires its Docker image to include Node.js, Yarn package manager for JS, and project dependencies. Our base `node:alpine` image comes with Node.js and Yarn already installed. So all we have to do is copy the contents of our local app directory into the image working directory and install dependencies with Yarn. Instead of doing just COPY to move app directory and RUN to install dependencies, we'll apply best practices to leverage Docker caching for this step:
```
COPY package.json /app
RUN yarn install 
COPY . /app
```

The best practice for projects that require dependencies is to split installing dependencies and moving the rest of the app: 
1. Copy your dependency list (for Node.js it's `package.json`) as a separate step 
2. Install dependencies with the package manager 
3. Copy the rest of your application code to the image working directory "app"


This way installing dependencies will get cached in Docker.  

We speed up the container launch using the cache, splitting copying the folder and installing dependencies into 3 steps instead of 2, so that the installation of dependencies is a separate layer and cached, thus speeding up the download.

Chances are you're using Docker for app development and are going to make frequent changes to your project's source code and then rerun your container. Installing project dependencies is often one of the most time-consuming operations in a Dockerfile, and it makes a lot of sense to make it into a separate layer to leverage Docker caching and speed up further Docker builds. 
 
If we do this in 2 steps as above (copy the whole app folder and install dependencies), . the Docker will re-set dependencies on subsequent container launches after making changes, and this is one of the longest operations, which may take several minutes. Long operations should be placed in a separate layer and cached.

If we make 3 layers, the first time we run the copy and install the dependency layer is cached, and the next time we run it, it is taken from the cache, provided that there are no changes in this file.
To speed up docker builds.  

First, we copy the `package.json` to the root directory. This file contains a list of package versions for your project and is handled by the package manager. It is stored in the root directory of Node.js projects.  


This approach is inefficient as it leads to a long image building time. 
When you don't make changes to your source code, Docker skips this step when while building a container. But normally one makes frequent changes to source code, and even a tiny change makes Docker run `yarn install` - one of the longest operations in the Dockerfile which can take several minutes. So to take advantage of cached Docker layers, it's better to split this step into two: 
1. Copy `package.json` to the "app" directory and install all dependencies for a project with Yarn (package manager for JS)
2. Copy the rest of the app code to the "app" directory of your image
 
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
In this case, Docker will map the 3000 port inside of the Docker container to the port 3000 on your machine. We map the port with the `-p 3000:3000` option, and the app will be available at [http://localhost:3000/](http://localhost:3000/) once the container is up. 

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
* []()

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
