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

In the previous versions of Docker, there was a requirement to start the file name with the capital letter (Dockerfile). It's not a technical mistake anymore to use lowercase (dockerfile), but it is still better to use the former to avoid confusing others. 

<a name="writedockerfile"></a>
## 6. Write Your Dockerfile 

<a name="buildimage"></a>
## 7. Build and Image from Dockerfile with Your App Inside

Build an image from Dockerfile and give it a name with `docker build . -t flatris`

<a name="runimage"></a>
## 8. Run Your Dockerized App (Docker Container)

Run your Docker container explicitly providing the port with `docker run . -it --rm -p 3000:3000 flatris`

<a name="seeapp"></a>
## 9. See Your App on Localhost

Go to the browser and see your app up and running on [localhost:3000 ](localhost:3000 ) 
 