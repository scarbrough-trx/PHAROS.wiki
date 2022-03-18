A Docker container is a portable image that can run as a sandboxed process on a local system or a server. Containers can be managed through the Docker Dashboard application. As such, a Docker container will require its own configurations and script that enable it to run as intended.


## Using Docker
Essentially it's a process of creating whatever project or application, as would be done normally. To make this into a Docker image, a 'Dockerfile' is added to the project. It might look something like:

```
# syntax=docker/dockerfile:1
FROM node:12-alpine
RUN apk add --no-cache python2 g++ make
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

Then build the above project as a Docker container with the following command in the containing directory:
```
$docker build -t my-project .
```

The container should be ready to run with the following command:
```
$docker run -dp 3000:3000 my-project
```

The container should appear in the Docker Dashboard, where it could be managed there also.



https://www.docker.com/


#Docker