Docker Compose lets you run more complex docker commands from a pre-defined set-up. That is you can create your complex commands in a yml syntax that docker-compose understands and interprets to run your docker request. Rather than typing long docker commands every time yourself.

### build against root docker-compose.yml file
``` docker
docker-compose build
```

### running against root docker-compose.yml file
``` docker
docker-compose up
```

### standard example
``` docker
version: '3'
services:
  web:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - /app/node_modules
      - .:/app
```
This makes use of the installed npm files, but uses the local source for app files. This means that changes can be made direct on the files, and are replicated direct into the running container instance. Not copied, but just referenced.

### example using dev dockerfile
``` docker
version: '3'
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - /app/node_modules
      - .:/app
```

### example running two containers and overriding start command on second one
``` docker
version: '3'
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - /app/node_modules
      - .:/app
  tests:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - /app/node_modules
      - .:/app
    command: ["npm", "run", "test"]
```
Running two containers one for exposing the website and one for running the tests