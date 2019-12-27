[Docker Swarm](https://docs.docker.com/engine/swarm/) is a native clustering solution for Docker.

# Commands
## Primary Commands
* node
* service
* swarm

## Configuration
* __Join a swarm:__ `docker swarm join --token SWMTKN-1-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX-XXXXXXXXXXXXXXXXXX [master ip]:[port given]`
* __Remove a node from swarm:__ `docker swarm rm [node]`
* __Leave a swarm:__ `docker swarm leave`
  * __Note:__ as a master you need to force it (`docker swarm leave -f`)

## Deployment
* __Deploy a service to the cluster with a name:__  `docker service create --name [name] [image] [command]`
* __Remove a service:__  `docker service rm [name]`

## Information
* __List nodes, status:__  `docker node ls`
* __List processes on a node:__  `docker node ps [self|node]`
* __Output information about a service:__  `docker service inspect [name]`
  * __More human-readable format:__  `docker service inspect --pretty [name]`
* __List services:__  `docker service ls`
* __Show logs of a service:__ `docker service logs [options] [name]`
* __Status of a service:__  `docker service ps [name|ID]`

## Scale Service
* __Alter replicas of a named service to the integer provided:__  `docker service scale [name]=[integer]`

## Update a Container

# Operations
## Create a Long-Running Generic Container
Sometimes you just need a container that lives in a swarm for a long time.  If you try to have the container execute `/bin/ash` or similar it will simply exit and never be shown as "up" since the command you asked it to run already completed.  Instead you'll need to use a long-running process like `top`.
* `$ docker service create shelltest arm32v6/alpine:latest top`

## Create a Swarm
* Pick a node to be the master.  On that node initialize the cluster.
```
$ docker swarm init
```
* It will give you a token.  For all other worker nodes in the cluster, run the `swarm join` command with that token and master address.
```
$ docker swarm join --token SWMTKN-1-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX-XXXXXXXXXXXXXXXXXX [master ip]:[port given]
```

# Troubleshooting
## Nodes Down After a Restart
Nodes will show as "down" after a restart and when inspected they show as "active." Currently the only solution is to completely remove and redeploy swarm.  From *master* `$ docker swarm rm [all nodes]`, then `$ docker swarm leave --force`.  From *nodes* `$ docker swarm leave`.  Then follow the creation steps once more to readd all nodes back to the cluster and recreate the master.