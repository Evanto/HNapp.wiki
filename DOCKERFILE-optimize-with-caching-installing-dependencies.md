## 4. Install Dependencies and Copy the Rest of Your App

Flatris app requires its Docker image to include Node.js, Yarn package manager for JS, and project dependencies. Our base `node:alpine` image comes with Node.js and Yarn already installed. So all we have to do is copy the contents of our local app directory into the image working directory and install dependencies with Yarn. There is an obvious but inefficient way of doing that:
```
COPY . /app
RUN yarn install 
```
Don't do this. The best practice for projects that require dependencies is to split installing dependencies and moving the rest of the app: 
1. Copy your dependency list (for Node.js it's `package.json`) as a separate step 
2. Install dependencies with the package manager 
3. Copy the rest of your application code to the image working directory "app"

```
COPY package.json /app
RUN yarn install 
COPY . /app
```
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
 