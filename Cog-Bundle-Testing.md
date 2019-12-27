[Cog](http://operable.io/) is a highly advanced chatbot whose real power is in its extendable [Bundles](http://cog-book.operable.io/sections/commands_and_bundles.html).  Developing Bundles can be difficult though without a good testing setup.  This project details how I have been testing Cog Bundles in development.  Huge thanks to [@so0K](https://github.com/so0k) for the help in figuring out the workflow.

# Environment Setup
Our environment for doing Bundle testing will consist of a few components:
* [Docker](https://www.docker.com/)
* [Docker Compose](https://docs.docker.com/compose/)
* [Cog](http://operable.io/)

You'll also need a `.env` file that contains environment variable information:

*.env*
```
COG_BUNDLE=[bundle name]
[Bundle Specific Environment Variables]
...
```

Finally you'll need a `docker-compose.yaml` file in the base directory of your repository.  This will tell Docker Compose how to retrieve the image, what command to run, and what volumes to mount.

*docker-compose.yaml*
```
version: '2'
services:
  command:
    image: [Docker repo or '.']/[project name]:[version tag]
    command: /home/bundle/cog-command
    # command: /home/bundle/cog-sub-command
    env_file:
      - ".env"
    volumes:
      - .:/home/bundle/[bundle name]
    network_mode: "bridge"
```

# Testing
* Commit your changes to your Bundle (`git commit -m 'Updated some things' && docker build .`).
* Choose a command in the bundle to test (such as 'help' or 'ping' or whatever).
* Run Docker Compose:
```
docker-compose run -e COG_COMMAND=[command to test] command
```

# Interactive Approach
The above is the strongly recommended way to do things but sometimes you'll need to attach a shell to a container to see what's going on.

```
docker run -it --rm \
  -e COG_COMMAND='[command in bundle]' \
  -e [Bundle Var]='[var value]' \
  [...]
  [bundle container]:[version] \
  /bin/sh
```