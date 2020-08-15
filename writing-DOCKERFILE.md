# Writing Dockerfile

Our ready Dockerfile: 
```
# getting base image from DockerHub
# take the node image from dockerhub as a base image to build our container on
FROM node:alpine

# sets the working directory, if doesn't exist creates it. 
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

To make our app work, we need our image to contain Node.js, Yarn package manager for JS, and project dependencies. Our base `node:alpine` image comes with Node.js and Yarn already installed. So we need to just copy the contents of our local app directory into the image working directory and install dependencies for our app with Yarn. One may think that it means writing `COPY /app` and `RUN yarn install`:
```
COPY . /app
RUN yarn install 
```
But don't do this, there is a better way. The good practice is if your project requires installing dependencies, copy your dependency list (package.json in Node.js or requirements.txt in Python) as a separate step before installing dependencies, then move your application code.

We speed up the container launch using the cache, splitting copying the folder and installing dependencies into 3 steps instead of 2, so that the installation of dependencies is a separate layer and cached, thus speeding up the download.

Chances are you're using Docker for app development and are going to make frequent changes to your project's source code and then rerun your container. Installing project dependencies is often one of the most time-consuming operations in a Dockerfile, and it makes a lot of sense to make it into a separate layer to leverage Docker caching and speed up further Docker builds. 
 
If we do this in 2 steps as above (copy the whole app folder and install dependencies), . the Docker will re-set dependencies on subsequent container launches after making changes, and this is one of the longest operations, which may take several minutes. Long operations should be placed in a separate layer and cached.

If we make 3 layers, the first time we run the copy and install the dependency layer is cached, and the next time we run it, it is taken from the cache, provided that there are no changes in this file.
To speed up docker builds.  

First, we copy the `package.json` to the root directory. This file contains a list of package versions for your project and is handled by the package manager. It is stored in the root directory of Node.js projects.  

COPY adds files from your Docker client’s current directory.

```
COPY package.json /app
RUN yarn install 
COPY . /app
```

### Note
People often copy the whole project directory at once and then install dependencies: 
```
 COPY . /app  
 RUN yarn install  
```
However, this approach is inefficient as it leads to a long image building time. 
When you don't make changes to your source code, Docker skips this step when while building a container. But normally one makes frequent changes to source code, and even a tiny change makes Docker run `yarn install` - one of the longest operations in the Dockerfile which can take several minutes. So to take advantage of cached Docker layers, it's better to split this step into two: 
1. Copy `package.json` to the "app" directory and install all dependencies for a project with Yarn (package manager for JS)
2. Copy the rest of the app code to the "app" directory of your image
 
```
 COPY package.json /app
 RUN yarn install
 COPY . /app  
```
This way installing dependencies will get cached in Docker and won't be repeated each time you run `docker build` after your source code changes. 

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
docker stop <your container id>
```
List all containers, including stopped ones: 
```
docker ps -a
```

#### Links

* [Dockerizing a Node.js web app](https://nodejs.org/de/docs/guides/nodejs-docker-webapp/)
* [How to Dockerize a Node.js application](https://buddy.works/guides/how-dockerize-node-application)
* [Node.js Application with Docker - Quickstart](https://www.digitalocean.com/community/tutorials/how-to-build-a-node-js-application-with-docker-quickstart)
* []()
* []()
* []()

