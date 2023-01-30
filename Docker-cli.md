Docker cli commands

`docker version`

`docker login`

Pull an image for docker from stack simplify

`docker pull stacksimplify/dockerintro-springboot-helloworld-rest-api:1.0.0-RELEASE`

Run the docker image on localhost/hello.  Give the app a name with --name rather than letting docker name it.
The use of -p is the mapping of the container port to the app port 80

`docker run --name app1 -p 80:8080 -d stacksimplify/dockerintro-springboot-helloworld-rest-api:1.0.0-RELEASE`
`http://localhost/hello`

To see a list of running containers 

`docker ps`

docker ps -a


