# Docker cli commands

`docker version`

`docker login`

### Pull an image for docker from stack simplify

`docker pull stacksimplify/dockerintro-springboot-helloworld-rest-api:1.0.0-RELEASE`

Run the docker image on localhost/hello.  Give the app a name with --name rather than letting docker name it.
The use of -p is the mapping of the container port to the app port 80

`docker run --name app1 -p 80:8080 -d stacksimplify/dockerintro-springboot-helloworld-rest-api:1.0.0-RELEASE`
`http://localhost/hello`

To see a list of running containers 

`docker ps`

use -q for id, use -a for all including stopped containers

`docker ps -a -q`

Connect to the linux container

`docker exec -it <container-name> /bin/sh`

`exit `to quit

Start and stop docker containers

docker start <container-name>

docker stop <container-name>

To remove the docker container

docker rm <container-name>

To remove the docker image

`docker images` to view what images are there

`docker rmi <id>`  to remove the physical image

## Create a Container

`docker create --name <container-name> myappimage`

Now when displaying a list of containers you can see the container is there but not running

Start the container 

`docker start <container-name>`
`<countainer-name>` to run the app




