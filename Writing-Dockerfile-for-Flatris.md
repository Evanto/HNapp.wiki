# Writing Dockerfile for Flatris App

Dockerfile is an instruction for Docker on to build an image. Docker will go through Dockerfile and execute in line by line, creating a layer (container) for each step and reflecting this in your console logs.  

## Steps 

1. [Create Dockerfile](#makedockerfile)
2. [Specify Base Image](#baseimage)
3. [Create and Set Working Directory](#setfolder)
4. [Install Dependencies and Copy the Rest of Your App](#depsinstall)
5. [Build Your App for Production](#buildapp)
6. [List Exposed Port](#portexpose)
7. [Specify Commands to Run Once Container is Up](#runatlaunch)

Here is a simple Dockerfile that we'll learn to write step-by-step in this post: 
```
# get base image from DockerHub to build your image on

FROM node:alpine

# create and set app working directory inside your image  
WORKDIR /app

# copy dependencies file to image
COPY package.json /app

# install project dependencies with Yarn package manager
RUN yarn install 

# copy contents of the current directory to the working directory of our container
COPY . /app

# Bundles the app into static files for production
RUN yarn build

# Map ports
EXPOSE 3000

# command to run once the container is up
CMD yarn start 
```

## Docker Directives Used in This Dockerfile

* **FROM** - pulls base image that you're going to build your image on from Docker Hub. Must be located at the top of Dockerfile. It will initialize the building stage.

* **WORKDIR** - sets the default working directory of your Docker image. If it doesn't exist, it creates it first. 

* **COPY** - adds files from your Docker client’s current directory to your image.

* **RUN** - runs the specified command(s) during the image building process. Each RUN creates a new layer on top of the current image.

* **EXPOSE** - exposes ports. The default protocol is TCP, but can also be UDP.

* **CMD** - defines the default command to be executed once your container is up. Dockerfile should end with CMD. 

<a name="makedockerfile"></a>
## 1. Create Dockerfile
Create a new empty file named Dockerfile without extension and open it in any code editor of your choice: 
```
touch Dockerfile
```
I'll use Sublime, it will create a file and open it automatically in one step: 
```
subl Dockerfile
```

<a name="baseimage"></a>
## 2. Specify Base Image

First, we need to define the base image that we're going to build our image on. Since we have a JS app, we'll use the node image from Docker Hub. We'll take the [node alpine container](https://hub.docker.com/r/mhart/alpine-node/) - a minimal Node.js built on Alpine Linux, which is much lighter than the node one. 

```
node:alpine
```
<a name="setfolder"></a>
## 3. Create and Set Working Directory 

Next, we create a working directory, let's call it "app", that will hold application code inside the Docker image, and set it as a working directory. WORKDIR directive does this in one step:   

```
WORKDIR /app
``` 
Here we told Docker to:
1. create a working directory named "app" if it doesn't exist
2. set it as a working directory to execute further commands from. 

People often write `RUN mkdir /app` directive before this line to create the directory, but that's not necessary.

<a name="depsinstall"></a>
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

<a name="buildapp"></a> 
## 5. Build Your App for Production

Run the command that will bundle the app into static files to the build folder for production: 
```
RUN yarn build
```
<a name="portexpose"></a>
## 6. List Exposed Ports

It's nice to inform readers of a Dockerfile about all exposed ports. In this case, we have only one port exposed. This line tells that port 3000 will be exposed to the outside once the container is launched: 

```
EXPOSE 3000
```
<a name="runatlaunch"></a>
## 7. Specify Commands to Run Once Container is Up 

Finally, add the command that you want to be executed by default once your container is up (after you run `docker run` on your image in the terminal). In your case, we want our app to get built and launch. 
```
CMD yarn start 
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
