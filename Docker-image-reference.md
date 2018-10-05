### Example basic image

``` docker
FROM node:alpine
WORKDIR '/app'
COPY package.json .
RUN npm install
COPY . .
CMD ["npm", "run", "start"]
```

### Example production deployment image

```docker
FROM node:alpine AS builder
WORKDIR '/app'
COPY package.json .
RUN npm install
COPY . .
RUN npm run build

FROM nginx
COPY --from=builder /app/build /usr/share/nginx/html
```

This creates the build container, and then copies output into the nginx container. Nginx will run by default so does not need to be referenced, and runs on port 80.

```docker
FROM node:alpine AS builder
WORKDIR '/app'
COPY package.json .
RUN npm install
COPY . .
RUN npm run build

FROM nginx
EXPOSE 80
COPY --from=builder /app/build /usr/share/nginx/html
```

This variation uses the EXPOSE {port} for the purposes of AWS ElasticBeanStalk