### General commands

``` docker
docker ps
```
List all the containers currently running on the host

``` docker
docker logs <container-id>
```
Gets the output from the container (after it has been started)

### Build commands

``` docker
docker build -f Dockerfile.dev .
```
To build a container that uses a non default name for the dockerfile

### Run commands

``` docker
docker run -p 3000:3000 808a9634cbca
```
To run a container that exposes the port

[Docker image reference](Docker-image-reference)