# Create a new docker image for a webapi

The following steps will be followed to create the docker image that can be published.

* Create Web Api
* Create Docker Image
* Create a container
* Run the container

## Create the WebApi

In visual studio create a new api project and include a docker file

## Create the docker image

using the docker cli create an image for the api project

`docker build -t <image-name> -f Dockerfile .`

View docker images 

`docker images`

## Run Docker image

-d specified run container in background and -p specified port mapping

`docker run -d -p 6001:80 --name <container-name> <image-name>`

## Create Container

use the --name argument to give the container a name followed by the name of the image to use

`docker create --name etz-api-container_i1 etz-web-api-image`

## Start the container

`docker start etz-api-container_i1`

## Browse to web page

`http://locahost:6001/weatherforcast`

## Stop the container

`docker stop etz-api-container_i1`



