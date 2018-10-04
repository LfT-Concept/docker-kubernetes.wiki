``` docker
docker build
```

docker ps => list all the containers currently running on the host

docker logs <container-id> => gets the output from the container (after it has been started)

docker build -f Dockerfile.dev . => to build a container that uses a non default name for the dockerfile

docker run -p 3000:3000 808a9634cbca => to run a container that exposes the port