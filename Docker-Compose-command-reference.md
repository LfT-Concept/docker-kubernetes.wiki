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