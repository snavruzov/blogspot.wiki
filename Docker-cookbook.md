# Docker container managements.

## Installation
Go to the link and install docker package following by the guide.

## Testing the docker
```sh 
$ docker run hello-world

Hello from Docker.
This message shows that your installation appears to be working correctly.
...
```

## Check running containers
```
$ docker ps
CONTAINER ID     IMAGE    COMMAND     CREATED         STATUS          PORTS           NAMES
```

## Docker run in interactive mode
```
$ docker run -it foo_bar_image
```

## Docker run in daemon mode
```
docker run -d foo_bar_image
```

## Docker access inside the container
```
$ docker exec -it foo_bar_image bash
```

## Docker remove the image that we ran recently
```
$ docker rm <image_id>
```
or we can tag the container while running with --name flag, e.g:
```
$ docker run --name foo_bar_docker -d foo_bar_image
```
and remove it by specifying the name tag instead of <image_id>

## Docker build your own container
Docker is built using **Dockerfile** special registered file name, locate and refer the file inside your project root folder and run the build.
```
$ docker build -t foobar/foo_bar_image .
```
Always try to use _username/image_name_ format to be able to push your project in the Docker Hub repository later on.

## Publish your docker container in the Docker Hub
```
$ docker push foobar/foo_bar_image
```
If this is the first time you are pushing an image, the client will ask you to login. Provide the same credentials that you used for logging into Docker Hub.
```
$ docker login
Username: foobar
WARNING: login credentials saved in /path/to/home/foobar/.docker/config.json
Login Succeeded
```

## Display Docker images
```
$ docker images
```

## Remove Docker image
```
$ docker rmi <image_id>
```

## Bulk remove of Docker images
```
$ docker images | grep '6 hours ago' | awk '{print $3}' | xargs --no-run-if-empty docker rmi
```

## Bulk remove of Docker containers
```
$ docker ps --filter "status=exited" | grep '6 hours ago' | awk '{print $1}' | xargs --no-run-if-empty docker rm
```
## Docker compose port exposing
```
By default, docker-compose run does not publish the service's ports. You can either pass the **--service-ports** option to publish the ports as they are defined in the docker-compose.yml, or use the -p option to publish all ports.
```

