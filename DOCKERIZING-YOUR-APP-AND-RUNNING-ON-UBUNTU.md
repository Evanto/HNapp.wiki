# Dockerizing Node App and Running it in a Container on Ubuntu

Let's see how to containerize your app by writing a Dockerfile, build an image from it, and run your build locally in Docker. The core workflow around the Dockerfile is: 

Write Dockerfile -> build an image from a Dockerfile with `docker build` -> run the image with `docker run`. 

We'll dockerize a JS app called [Flatris](https://github.com/timurb/flatris) from GitHub. 


 

## Steps

1. [Install Docker ](#installdocker)
2. [Test Docker installation with `docker ps`](#testdocker)
3. [Add current user to Docker group if necessary: `exec su -l $USER`](#adduser)
4. [Clone app with `git clone` and go to the project directory `cd flatris`](#cloneapp)
5. [Create Dockerfile in app director: `subl dockerfile`](#adddockerfile)
6. [Write Dockerfile](#writedockerfile)
7. [Build named image from dockerfile: `docker build . -t flatris`](#buildimage)
8. [Run Docker container providing the port: `docker run . -it --rm -p 3000:3000 flatris`](#runcontainer)
9. [See your app on `localhost:3000`](#seeapp)


<a name="installdocker"></a>
## 1. Install Docker
I installed Docker by following all the steps of the official installation guide [Install Docker on Ubuntu](https://docs.docker.com/engine/install/ubuntu/). As a text editor for writing the Dockerfile, I'll be using Sublime text editor with Dockerfile syntax highlighting. You can use any editor of your choice. 
Check Docker version: 
```
docker -version
```
List all available Docker commands: 

```
docker
```

<a name="testdocker"></a>
## 2. Test Docker Installation

After installing Docker, run  
```
docker ps
```
If as a result, you're getting the following error, you need to add your current user to the `docker` group.

```
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied
``` 

<a name="adduser"></a>
## 3. Add Current User to the Docker Group
Here is a short instruction on how to do this: [Add Current User to the Docker Group on Ubuntu](https://github.com/Evanto/qna/wiki/DOCKERFILE-add-used-to-group-docker). 

<a name="cloneapp"></a> 
## 4. Clone the App That You’re Going to Dockerize 
Clone the Flatris app that we're doing to dockerize and go to the project directory:

```
git clone https://github.com/timurb/flatris.git
cd flatris/
```

<a name="adddockerfile"></a> 
## 5. Create Dockerfile

In the root of your project directory create a new empty file named Dockerfile without any extension and open it in any code editor of your choice: 
```
touch Dockerfile
```
I'll use Sublime. This will create a file and open it automatically in one step: 
```
subl Dockerfile

```
In the previous versions of Docker, there was a requirement to start the file name with the capital letter (Dockerfile). It's not a technical mistake anymore to use lowercase (dockerfile), but it is still better to use the former to avoid confusing others. 

<a name="writedockerfile"></a>
## 6. Write Your Dockerfile 
Use this instruction to write your Dockerfile for Flatris app:
* [Writing a simple Dockerfile for Node.js App](https://github.com/Evanto/HNapp/wiki/Writing-Dockerfile-for-Flatris)

<a name="buildimage"></a>
## 7. Build Docker Image from Dockerfile 

Build an image from Dockerfile using the `docker build` command with options. It's a good idea to name your images as it makes it easier to identify and use them further. Here we use the `-t` flag to build an image with the name "flatris": 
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

<a name="runimage"></a>
## 8. Run Docker Container Based on Your Image

Run your Docker container based on the image you've just built. You must explicitly provide port mapping in `docker run` command:

```
docker run . -it --rm -p 3000:3000 flatris
```
Here: 
`-p 3000:3000` - Docker will map port 3000 of your host machine to port 3000 in the Docker container. The app will be available at [http://localhost:3000/](http://localhost:3000/) once the container is up. 
`-it ` - makes a container start in an interactive mode that allows you to interact with /bin/bash - have a bash session inside the container. It takes you inside the Docker container. 
`--rm` - will remove the container once it's stopped to avoid cluttering your machine with old heavy containers. 

Output: 
```
eve@private-199:~/Develop/flatris$ docker run -it --rm -p 3000:3000 635288eaf026 
yarn run v1.22.4
$ babel-node server/start-prod.js
Firebase not configured
> Ready on http://localhost:3000

```

<a name="seeapp"></a>
## 9. See Your App on Localhost

Go to the browser and see your app up and running on [localhost:3000](localhost:3000). 

Double-check that your container launched successfully and mapped ports correctly (lists all running containers): 
```
docker ps
```

Output: 
```
eve@private-199:~/Develop/flatris$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
362772d0d584        flatris        "docker-entrypoint.s…"   3 minutes ago       Up 3 minutes        0.0.0.0:3000->3000/tcp   zealous_montalcini

```
 