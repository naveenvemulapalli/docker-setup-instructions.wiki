Welcome to the docker-setup-instructions wiki!

### Install docker:

    sudo apt install docker.io

Verify docker version:

    docker -v

### Download & Create Images

Run hello-world to confirm connection with docker hub:

    docker run hello-world

Add required user to docker group:

    sudo usermod -aG docker linbutu

(Optional) Install docker-compose:

    sudo apt install docker-compose

Create a new folder "test" and create a sample web page index.html inside it:

    <html>
            <head><h1>Test Page</h1>
                    <title>Test Page</title>
                    <body>Test page content....</body>
    </html>


create a new Dockerfile:

    FROM centos:centos6
    RUN yum install -y httpd php
    COPY test /var/www/html/test
    EXPOSE 80
    ENTRYPOINT /usr/sbin/httpd -DFOREGROUND

Create new image (make sure you are in the directory where above Dockerfile exists):

    docker build -t my_web:latest .

Run the image:

    docker run -d -P my_web:latest

Check the images running:

    docker ps

Verify docker configuration:

    docker inspect my_web

Copy local file to docker image:

    docker cp index.html my_web:/var/www/html/test/

### Start a docker image:
    docker start latest
### Stop a docker image:
    docker stop latest

Log into bash shell of a specific image: (Get the image ID by running the command 'docker ps')

    docker exec -i -t df60e4ffb636 /bin/bash

### See all images

    docker images

    docker images -a

### Remove an existing image:

First, run this command to see all images with their "image id":

    docker images -a
Then, delete selected image as follows:

    docker rmi <ImageId>

If it returns an error saying it is in use by stopped container etc. then delete using the force switch:

    docker rmi -f <ImageId>

### Committing changes to image: (to test)
    docker commit <image id> my_web/my_app:latest

Tried these commands, but none of them worked? (Work in progress)

    docker run -it --rm -p 8080:8080 -v /home/linbutu/docker/test/tomcat-users.xml:/usr/local/tomcat/conf/tomcat-users.xml -v /home/linbutu/docker/test/webapps:/usr/local/   		tomcat/webapps tomcat:8

with sudo also tried. Also tried to find out if it works with only "tomcat-users.xml", but in any case it did not work. I guess the problem is with the permission? So, it looks like the only solution that worked is supplying the updated users file when
initially creating the docker image itself.
 
This is what helped: https://stackoverflow.com/questions/42692206/docker-tomcat-users-configuration-not-working
