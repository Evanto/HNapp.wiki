# Dockerizing Node App and Running it in a Container on Ubuntu

Let's see how to containerize your app by writing a dockerfile, build an image from it, and run your build locally in Docker. The core workflow around the dockerfile is: 

Write Dockerfile -> build an image from a Dockerfile with `docker build` -> run the image with `docker run`. 

We'll dockerize a JS app called [Flatris](https://github.com/timurb/flatris) from GitHub. 


 

## Steps

1. [Install Docker ](#installdocker)
2. [Test installation with `docker ps` (make sure there are no errors)] (#testinstallation)
3. [Add your current user to the `docker` group (if necessary)](#adduser)
4. [Clone the app you’re going to dockerize (flatris) with `git clone` and go to the project directory `cd flatris`](#cloneapp)
5. [In the root of your project directory, create dockerfile: `subl dockerfile` if using Sublime text editor](#adddockerfile)
6. [Write your dockerfile](#writedockerfile)
7. [Build an image from dockerfile and give it a name with `docker build . -t flatris`](#buildimage)
8. [Run your Docker container explicitly providing the port with `docker run . -it --rm -p 3000:3000 flatris`](#runcontainer)
9. [See your app on [localhost:3000](localhost:3000)](#seeapp)


<a name="installdocker"></a>
## 1. Install Docker
I installed Docker by following all the steps of the official installation guide [Install Docker on Ubuntu](https://docs.docker.com/engine/install/ubuntu/). As a text editor for writing the dockerfile I'll be using Sublime text editor with dockerfile syntax highlighting. You can use any editor of your choice. 
Check Docker version: 
```
docker -version
```
List all available Docker commands: 

```
docker
```
<a name="testinstallation"></a>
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
Clone the app you’re going to dockerize - in our case, it's Flatris, and go to the project directory:
```
git clone https://github.com/timurb/flatris.git
cd flatris/
```

<a name="adddockerfile"></a> 
## 5. Create Dockerfile

In the root of your project directory, create dockerfile: `subl Dockerfile` if using Sublime text editor. This will create a new empty dockerfile and open it in Sublime. 
In the previous versions of Docker, you could write the file name only from the capital letter (Dockerfile). Today, it's not a mistake anymore to use lowercase (dockerfile), but kind of good practice to still use the former to avoid confusing anyone. 

<a name="writedockerfile"></a>
## 6. Write Your Dockerfile 

<a name="buildimage"></a>
## 7. Build and Image from Dockerfile with Your App Inside

Build an image from dockerfile and give it a name with `docker build . -t flatris`

<a name="runimage"></a>
## 8. Run Your Dockerized App (Docker Container)

Run your Docker container explicitly providing the port with `docker run . -it --rm -p 3000:3000 flatris`

<a name="seeapp"></a>
## 9. See Your App on Localhost

Go to the browser and see your app up and runnung on [localhost:3000 ](localhost:3000 ) 
 