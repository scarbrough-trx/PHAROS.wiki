A Docker container is a portable image that can run as a sandboxed process on a local system or a server. Containers can be managed through the Docker Dashboard application. As such, a Docker container will require its own configurations and script that enable it to run as intended.

We are using Docker because it enables developers to get started with existing projects relatively quickly.


## Getting Started

First, register an account with Docker Hub, at https://hub.docker.com/. After registering the account and doing whatever configuration is necessary, install the Docker Desktop client. We will also need the Docker CLI, which enables Docker to be used in the command line.

**Note:** When registering a Docker Hub account, make a note of the username/ID, as the portal logins sometimes don't work with the registered email address.

There is a 'Getting Started' container, which has an nginx server and a few Web pages, that can be fetched and run. To see this demo in action, run the following command in PowerShell or Windows Terminal:

```
docker run -d -p 80:80 docker/getting-started
```

Navigate the browser to http://localhost to view the site.


## Creating an Image From an Existing Project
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

----
## Pushing Image to Docker Hub
The image must be associated with a Docker Hub repository, and have a tag.

```
docker tag local-image:tagname new-repo:tagname
docker push new-repo:tagname
```

The following is an example of the commands I used to push an image to the Docker Hub:
```
PS C:\Users\emma> docker login
Authenticating with existing credentials...
Login Succeeded
PS C:\Users\emma> docker tag wolserv:dev scarbrough-hub/test-application:dev
PS C:\Users\emma> docker push scarbrough-hub/test-application:dev
The push refers to repository [docker.io/scarbrough-hub/test-application]
e7a596a1b658: Pushed
d89241eb9d34: Pushed
bb19eedc1dad: Pushed
d1597429d57f: Pushed
c891b6c5469a: Pushed
ad6562704f37: Pushed
dev: digest: sha256:21246c862f7534b82596800d8865a8ee7a4348a94c44a7c3c5f4d16c37c70981 size: 1578
```

----
## Recommended Image Tags
- latest
- stage
- production

----
## Useful Commands

```
$docker image ls | grep [application-name]
$docker build -t [application-name]:latest
$docker build -t [application-name]:test
docker run -dp 3000:3000 [my-project]
```

----
## Volumes
In Docker, volumes should be created if we want the application data to be persistent. A Docker volume is very much like a partition, with its own Linux file system. This can't be inspected until an image is configured to use and populate it with data.

If a service or database server image is to use the volume, this must be declared in the service section of docker-compose.yml and at the end of the file, e.g.

```
test.db:
    image: mcr.microsoft.com/mssql/server
    environment:
        - SA_PASSWORD=TestDB123
        - ACCEPT_EULA=Y
     ports:
        - "1433:1433"
     volumes:
        - test-datastore:/var/opt/mssql
...
volumes:
    - test-datastore:/var/opt/mssql
```

----
## SQL Server Image 
In order to set up a database for the Docker application, it's necessary to have a base Microsoft SQL Server image. We can pull this from an external repository:

```
docker pull mcr.microsoft.com/mssql/server:2019-latest
```

The following command will initialise the database, configuring it to have the name 'testdb', run on port 1433, and with the default login password of 'TestDB123'. The database will use the test-datastore volume to make its data persistent:

```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=TestDB123" -p 1433:1433 --name testdb -v test-datastore:/var/opt/mssql -d mcr.microsoft.com/mssql/server:2019-latest
```

In order to get a .NET application working with a SQL Server running as a Docker image, it might be necessary to use 'host.docker.internal' in the connection string as the host name, e.g.

```
"ConnectionStrings": {
  "DefaultConnection": "Server=host.docker.internal;Initial Catalog=dockertest;Integrated Security=false;User ID=SA;Password=StandardPass56"
}
```

If, for some reason, the project references an older database connection in *Connected Services* and *Secrets.json*, these must be removed, as the application will otherwise revert to that.

As for the *docker-compose.yml* configuration, this seems to work:

```
version: '3.4'

services:
  dotnet-core-6-mvc:
    image: ${DOCKER_REGISTRY-}dotnetcore6mvc
    build:
      context: .
      dockerfile: Test-MVC/Dockerfile

  DockerSqlServerNew:
    image: mcr.microsoft.com/mssql/server
    environment:
    - SA_PASSWORD=StandardPass56
    - ACCEPT_EULA=Y
    ports:
    - "1443:1433"
```

After running '*docker-compose build*' and '*docker-compose up*', the Docker registry should list a container that includes the DB service with the application.

----
## Docker and Visual Studio
The first step is to set up Docker support in the Visual Studio project:
- Right-click on the project root, and select '*Add*' -> '*Docker Support...*'.
- Right-click on the project root again, and select '*Add*' -> '*Container Orchestrator Support...*'.

At this point, there should be a docker-compose section in the Visual Studio solution, with *.dockerignore* and *docker-compose.yml* files in the solution directory. There will also be a hidden override file there, plus a Dockerfile within the project. Combined, these should enable other developers to replicate the process of creating the images.

The *docker-compose.yml* file should initially contain the following:

```
version: '3.4'

services:
  dotnet-core-6-mvc:
    image: ${DOCKER_REGISTRY-}dotnetcore6mvc
    build:
      context: .
      dockerfile: Test-MVC/Dockerfile
```

Also, the Visual Studio debug options will be replaced with the configuration for *Docker Compose*. To run the project using IIS Express again, just click the drop-down with '*docker-compose*' and select the original project name.

The .NET Core application will run as a Docker container, referenced in the Docker registry. Aside from not being able to connect to a local database server, it runs well enough.

----
## Multi-Service Containers

The problem I'd been set:
We have an application that consists of the following:
- Service database (MS SQL Server)
- Service API: This would fetch and write to the database. This is a .NET Core API.
- Service GraphQL: A Node.js application that would interact with the API to fetch data.
- Service Admin Interface: The Node.js application that renders in the browser and renders output returned by GraphQL. 

As we can see, the above are the dependencies to get the Service Admin Interface tested and deployed. The problem was that other developers needed to set up their local instance of the database, fetch all the services from their repositories, install the Node.js modules and configure everything to run in the correct order.
We are using Docker as a solution to this - basically trying to make all the services, readily configured, available as a single Docker container in the Azure Container Registry.

Essentially, when running 'docker-compose' in Visual Studio, the container will be listed in Docker Desktop.
It's name will be something like 'dockercompose[registry-number]'. Under this will be listed the image names. A container basically consists of the images being run from the Docker registry.

What does the SQL container use? Well, it simply uses the stock MSSQL image that was pulled from Docker's own registry.

----
## Troubleshooting

1. Open PowerShell as admin, and use the following:

   ```
   & 'C:\Program Files\Docker\Docker\DockerCli.exe' -SwitchDaemon
   ```

2. In many cases the problem is caused by the Docker Engine failing to start. The indicators for this are the coloured bar at the lower left of the desktop GUI, and the set of ions to the right of the Windows task bar.

3. Try enabling the Windows Subsystem for Linux (Turn Windows features on or off), and installing the latest WSL kernel update.

----
## Other Information

