# Creating a Dockerfile

Our ready Dockerfile: 
```
# getting base image from DockerHub
# take the node image from dockerhub as a base image to build our container on
FROM node:alpine

# create working directory "app" for our app
RUN mkdir /app
# run commands from the "app" directory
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
# command launched by default once the image is up. yarn start starts the web server
CMD yarn start 
```

## Create Dockerfile
Create a new empty file named Dockerfile and open it in any code editor of your choice: 
```
touch Dockerfile
```
I'll do it in Sublime, that will create a file and automatically open it in one step: 
```
subl Dockerfile
```
## Add Base Image

First, we need to define the base image that we're going to build our image on. Since we have a JS app, we'll use the node image from Docker Hub. We'll take the alpine container, which is much lighter that the node one. 

```
node:alpine
```
Next, we'll create a working directory named "app" for our app: 
```
RUN mkdir /app
```
