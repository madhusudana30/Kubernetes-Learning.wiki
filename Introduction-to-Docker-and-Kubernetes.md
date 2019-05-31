**Install Docker in Linux and Run the Daemon**

`sudo su `

`yum install docker `

`service docker start`

**Docker Fundamentals**

* Docker runs on Container based Management.

* Docker Client -Server Architecture:

* Docker Client - command line  interacts with Docker Daemon.

* Docker Client GUI- Kitematic





* Run docker container in background:

* docker run -d imagename 

* list all docker runs and background docker

* docker ps -a

* Name docker:

* docker run -name hello image name 

* docker inspect dockerimageid (backgorund id)


**Docker Port mapping and logs Command:**

* docker run -it -p 8888:8080 tomcat:8.0

* ctl + c to exit

* docker logs dockerId: To see the logs.

Docker Image:

docker history dockerimage:tag

**Build Docker Images:**

* Docker File is a text document that contains instructions to assemble image.

**Create docker file:**
* touch Dockerfile (Name should be Dockerfile without any extention)

if docker file is in different location provide -f option while building an image.

**Build Docker Image:**

* docker build -t name/imageName . (. specifies Dockerfile is available in current directory)

* Docker Images are persistent and read only

**Ways to Build Docker Image:**

* Commit changes made in docker container
* Write a Dockerfile.
* Docker commit saves changes made in Docker Container and creates a new Image.
* get docker container id
* `docker ps -a`

* `docker commit containerId  userName/imagename:version`

* creates a new image and returns the container id.

* spin of container with new image.

* Try with the Debian image to build openldap 

**Dockerfile in Depth:**

* Each run command will execute the command on the top writable layer of the conainer and then commit the container as a new image.

* The New image is used as a next step in Dockerfile. So each run instruction creates a new image layer.

* Its Recommended the  chain the run instructions in Dockerfile to reduce the number of image layers it creates.

* Aggregate the number of instructions in single Run command in Dockerfile.

` RUN apt-get update && apt-get install`

* Sort multi line arguments for readability.

**`CMD comamnds`** 

**CMD instruction specifies what command to run during the start up of Docker container.**

`CMD ["echo","hello-world"]`

* Docker build and run to see message.

* Override the CMD instruction while running docker container.

**Docker Cache:**

* Each time docker executes an instruction it builds a new image layer.

* If there is no change in instruction, next time Docker executes an instruction it reuses the image layer.
** Specify No Cache Instruction**
**--no-cache=true to avoid caching.**

**Copy Instructions**
* Copy instruction copies files or Directories from build context and adds them to  the file system of Docker Container.

* touch abc.txt
* vi Dockerfile
* COPY abc.txt /src/abc.txt

* docker build -t username/imagename .

* successfully build image id:

* docker run -t image id to enter into docker file system of container.
* cd src
* ls

* ADD instruction is similar to COPY but ADD can download from internet and unpack compressed files.

**PUSH Docker Image to Docker hub**
* https://hub.docker.com
* signup for docker hub account.

> official images are preferred.

* User always version instead of latest tag of image.
* User docker hub credentials to push image to docker hub.

**Containerize the Simple Web Application**


*** see ip address of docker machine**

* docker-machine ls

**Run commands inside the Running Docker container **

* docker exec -t containerId bash(which command to run)

* `ps axu ` displays all running process in the container.









