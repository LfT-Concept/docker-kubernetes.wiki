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
docker build .
```
To build a standard container 

``` docker
docker build -f Dockerfile.dev .
```
To build a container that uses a non default name for the dockerfile

### Run commands

``` docker
docker run -p 3000:3000 808a9634cbca
```
To run a container that exposes the port

``` docker
docker run -p 3001:3000 -v /app/node_modules -v $(pwd):/app 62eb017ea53e
```
To run a container that directs back to a folder outside of the container, to allow for automatic updates to code change

``` docker
docker run -it 808a9634cbca npm run test
```
To run a container that provides stdin/out interaction and overrides the default CMD with a new one. In this case instead of 'npm run start', it will run 'npm run test'

``` docker
docker exec -it 808a9634cbca npm run test
```
To re-use an existing container that provides stdin/out interaction and run a second command.
> Not recommended: suggest using a second service in docker-compose 

### Attach commands
```
docker attach 808a9634cbca
```
To attach to `stdin`, `stdout` and `stderr` of the primary process inside the container.
> Note that command attaches to the primary process only, running inside the container. In the example above, docker attach will attach to ```sh``` process



``` docker
docker run -it 808a9634cbca // with default command CMD ["npm", "run", "start"]
docker attach 808a9634cbc sh
```
In the example above, docker attach will attach to `stdin`, `stdout` and `stderr` of the `npm` process, and not `sh`

[Docker image reference](Docker-image-reference)