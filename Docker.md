# Table of Contents

* [Configuration](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#configuration)
* [Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#operations)
  * [Information](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#information)
  * [Images](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#images)
  * [Containers](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#containers)
  * [Networking](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#networking)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#procedures)
  * [Attach Shell to Running Container](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#attach-shell-to-running-container)
  * [Conventional Servers](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#conventional-servers)
  * [Updated, Commit](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#update-commit)
  * [Build, Tag, and Push](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#build-tag-and-push)
  * [Remove Containers Associated with Image](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#remove-containers-associated-with-image)
  * [Cleanup](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Docker#cleanup)

[Docker](www.docker.com) is a container engine.  This means it manages LXC-based containments, lightweight virtual machines.  Containments can be an excellent way to isolate applications from the rest of the running system as well as deliver them with their own custom libraries, configuration files, and environments.

# Configuration

* __Install a specific version of Docker CE:__ `VERSION='some.version.code' bash $(curl -fsSL get.docker.com)`

# Operations

## Information

* __Retrieve general information:__ `docker info`

## Images

* __List images:__ `docker images`
* __Remove image:__ `docker rmi [name]`

## Containers

* __Create a Data Container:__ `docker volume create --name [name]`
* __Export a container's filesystem:__ `docker export -o filesystem-name.tar [name]`
  * __Note:__ this will NOT export the contents of mounted Volumes.
* __List running containers:__ `docker ps`
* __List all containers:__ `docker ps -a`
* __Run a container:__ `docker run [name]`
* __Run a container as a daemon:__ `docker run -d [name]`
* __Run a container as a daemon with EXPOSEd ports randomly mapped:__ `docker run -d -P [name]`
* __Run a container as a daemon with EXPOSEd ports mapped explicitly:__ `docker run -d -p [source port]:[container port] [name]`
* __Run a container with interactive terminal:__ `docker run -it [name]`
* __Run a container with interactive terminal and running a shell:__ `docker run -it [name] /bin/bash`
* __Run a container with environment variables:__ `docker run -e SOMEVAR1="SOMEVALUE1" -e SOMEVAR2="SOMEVALUE2" [name]`
* __Run a container and override its entrypoint:__ `docker run -it --entrypoint /bin/ash [name]`
* __Save a container's image for all tags:__ `docker save -o backup-name.tar [name]`
* __Save a container's image for the latest tag:__ `docker save -o backup-name.tar [name]:latest`
* __Stop a container:__ `docker kill [name]`
* __Remove a container:__ `docker rm [name]`

## Networking

* __Show network address used by a container:__ `docker inspect --format '{{ .NetworkSettings.IPAddress }} [container name or ID]'`
* __Show ports used by a container:__ `docker port [name]`

# Procedures

## Attach Shell to Running Container

* After running a container, identify the container ID and use with `docker exec`.

```
docker ps
docker exec -it [container id] /bin/sh
```

## Conventional Servers
* Run an nginx server detached and accessible by port 80.

```
docker run -d -p 80:80 --name webserver nginx
```

* Run a [Raspberry Pi](https://www.raspberrypi.org)-focused [Redis](http://redis.io) server with incoming port 6379 mapped to container port 6379 as a daemon with a name, "redis."

```
docker run -d -p 6379:6379 --name redis frozenfoxx/rpi-redis
```

## Update, Commit

* Updating an image is relatively straightforward and can allow you to make custom modifications from a default image.

```
docker pull [user]/[image]
docker run -it [user]/[image] /bin/bash
[modify]
exit
docker ps -a
[take note of Container ID for image recently modified]
docker commit -m '[commit message]' -a '[author]' [Container ID] [youruser]/[image name]:[version tag]
```

## Build, Tag, and Push

* Building your own Docker image requires a Dockerfile.  Create one and edit it to suit.

```
touch Dockerfile && vim Dockerfile
```

* After completing the initial Dockerfile is completed if it references any other files to be copied into the image place them in the current directory.
* Run the `build` command and use `-t` to tag it to a version and repository.

```
docker build -t [dockerhub username]/[dockerhub project name]:[version] .
```

* If the new image is the latest, tag it as such.

```
docker tag [image id] [dockerhub username]/[dockerhub project name]:latest
```

* Make sure you're logged into Docker Hub

```
docker login
```

* Push to Docker Hub

```
docker push [dockerhub username]/[dockerhub project name]
```

## Remove Containers Associated with Image

```
docker ps -a | grep [Image ID] | awk '{print $1}' | xargs docker rm
```

## Cleanup

Docker unfortunately doesn't do much with automated cleanup.  The following are the most common cleanup operations.
* __Remove dangling/exited containers:__ `docker container prune` __or__ `docker rm -v $(docker ps -a -q -f status=exited)`
* __Remove dangling/unwanted images:__ `docker image prune` __or__ `docker rmi $(docker images -f "dangling=true" -q)`
* __Remove dangling volumes:__ `docker volume prune` __or__ `docker volume rm $(docker volume ls -f dangling=true -q)`

__Note:__ if there are no exited containers, dangling images, or dangling volumes you will get an error that *"docker volume rm" requires at least 1 argument(s).*
