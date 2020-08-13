# Steps

1. Install Docker 
2. Add your current user to the `docker` group
3. Test installation with `docker ps` (make sure there are no errors) 
4. Clone the app you’re going to dockerize (flatris) with `git clone` and go to the project directory `cd flatris`
5. In the root of your project directory, create dockerfile: `subl dockerfile` if using Sublime text editor
6. Write your dockerfile
7. Build an image from dockerfile and give it a name with `docker build . -t flatris`
8. Run your docker container explicitely providing the port with `docker run . -it --rm -p 3000:3000 flatris`
9. See your app on [localhost:3000 ](localhost:3000 ) 
