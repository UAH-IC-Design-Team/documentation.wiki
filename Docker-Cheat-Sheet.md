# Docker

# Docker Lexicon
- **image:** An isolated file system that contains everything needed to execute the application minus peripherals such as volumes. 
- **container:** An instantiation of an image with peripherals.
- **volume:** A mount for permanent/longterm/networked storage that may persist beyond the life of a container
- **Dockerfile:** The file that defines how an image is built.
- **container repository:** A repository that follows the docker standard for holding and distributing docker containers. 


# Common Commands

## help
Output list of all commands
```bash
docker help
```
Output help on COMMAND
```bash
docker COMMAND --help
docker container --help
```
Output help on SUBCOMMAND
```bash
docker COMMAND SUBCOMMAND --help
docker container attach --help
```

## image
The `image` command consolidates all commands relating to interacting with docker images. 

List the images
```bash
# list all full images
docker image ls 
# list all images including intermediate (partial)
docker image ls -a 
```

Remove images
```bash
docker image rm IMGAGE_ID
```

Prune untagged images. This is important because a lot of partial or unused images can be built up when designing a docker file that can take up lots of storage.
```bash
docker image prune
```

Pull image from repository
```bash
docker image pull NAME:tag
# for example
docker image pull hpretl/iic-osic-tools:latest
# If an image with the same name and tag exists on the local system, but is a different digest (different version), 
# docker will untag the local (old) version and put the new version in with the current tag. 
# If there is no new digest then docker will do nothing. 
```

## container
The `container` command consolidates all commands relating to interacting with docker images.

Run a container
```bash
docker container run [OPTIONS] IMAGE [COMMAND] [ARG...]
# Look at docker container run --help for more information
```

List the containers. 
```bash
# lists all running containers
docker container ls  
# lists all running and stopped containers
docker container ls -a 
```

Prune stopped containers
Pruning is important because unless the `--rm` flag is set when running a container, the stopped container will stay in storage until it is pruned consuming storage.
```bash
docker container prune 
```


## Old Aliases
`docker build`
The `build` command creates an image as specified in the [Dockerfile](https://docs.docker.com/engine/reference/builder/). The command is actually an alias for `docker image build`; a hold over from a previous cli version.

`docker pull`
An alias for `docker image pull`.

`docker run`
An alias for `docker container run`.


