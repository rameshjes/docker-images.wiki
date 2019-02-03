* To Pull a Docker image from the Docker hub, we can use the command
* * **docker pull <image-name:tag>**

* To run that image, use command
* * **docker run <image-name:tag>** or **docker run <image-id>**
* * docker run hello-world   (run image with name, if it does not find locally then it will download from docker hub)

* * Example using terminal

![Docker Example using Terminal](https://github.com/rameshjesswani/docker-study/blob/master/images/docker_image.png)

* To list down all the image in our system, we can give the command
* * **docker images**

* List down all the running containers, use command
* * **docker ps** (ps stands for processes)

* List down all containers(even they are not running), use command
* * **docker ps -a**

* * Inlcude example

# Start/Stop Containers

* To start/stop containers by just running a command from there terminal, we need to specify container id as parameter

* To start the container, use the command
* * **docker start <container id>**  (This can be determined by listing all containers (docker ps -a(

* To stop the container, use the command
* * **docker stop <container id>**

# Deleting Containers/Images

* To delete the container, use the command(but first stop the container)
* * **docker rm <container name>**

* To delete an image, we can use:
* * **docker rmi <image id>**  (rmi stands for remove images)
* * **docker rmi <repo:tag>**

* To map port from docker image:
``` docker run -p <HOST_PORT>:<CONTAINER:PORT> IMAGE_NAME ```
```docker run -p 8983:8983 solr4.5```

# Run Docker file present in local
## First build it and then use run command 

* ``` docker build . -t [tag] -f /path/to/Dockerfile```
* ``` docker build . -t defacto_java:latest -f dockerfile ```
* check images ``` docker images```
* To run : ```docker run defacto_java```

# Perform operations in docker container
* ```docker exec -it container_id bash```
Where ```-it``` is for interactive model

# Docker Compose Commands (docker compose: activates multiple containers on one time)
* ```docker-compose build``` (Works similar as ```docker build```)
* ```docker-compose up``` (works similar as ```docker run```)
* These commands are executed in the directory where ```YAML``` file is present for building the compose file
* **To build docker image, we need docker file**
* **To build docker compose, we need YAML file**

# Rename docker image
```
docker tag img_id(3 chars are enough) username/image_name:tag
docker tag cff rameshkjes/solr4.5:latest
```

# Push docker image
* First give your image a tag : ```docker tag image_id yourhubusername/img_name:tag_name```
* Push image to docker: ```docker push yourhubusername/img_name```

# Force Docker Compose to Pull Latest Image each time when it is executed
* ```docker-compose down``` Stops containers and removes containers, networks, volumes, and images created by up.


```
docker-compose down && docker-compose build --pull && docker-compose up -d
```

# When to use ``-rm``` while running image/container

docker run -it --rm ...

* Running containers with --rm flag is good for those containers that you use for very short while just to accomplish something, e.g., compile your application inside a container, or just testing something that it works, and then you are know its a short lived container and you tell your Docker daemon that once its done running, erase everything related to it and save the disk space.