- [What is Docker?](#what-is-docker)
- [Why Docker and containers?](#why-docker-and-containers)
- [Docker desktop and toolbox](#docker-desktop-and-toolbox)
- [Docker tools and building blocks](#docker-tools-and-building-blocks)
- [Creating a simple container](#creating-a-simple-container)
- [Docker images and containers](#docker-images-and-containers)
  - [Using external (pre-built) images](#using-external-pre-built-images)
  - [Building your own image](#building-your-own-image)
  - [Running a container based on your image](#running-a-container-based-on-your-image)
  - [Images are read-only](#images-are-read-only)
  - [Image layers](#image-layers)
    - [One important optimization potential](#one-important-optimization-potential)
  - [Managing images and containers](#managing-images-and-containers)
    - [Stopping and restarting containers](#stopping-and-restarting-containers)
    - [Attached and detached containers](#attached-and-detached-containers)
    - [Entering interactive mode](#entering-interactive-mode)
    - [Executing commands inside a conatainer](#executing-commands-inside-a-conatainer)
    - [Deleting images and containers](#deleting-images-and-containers)
      - [Removing stopped containers automatically](#removing-stopped-containers-automatically)
  - [A look behind the scenes: inspecting images](#a-look-behind-the-scenes-inspecting-images)
  - [Copying files into and from a container](#copying-files-into-and-from-a-container)
  - [Naming and tagging containers and images](#naming-and-tagging-containers-and-images)
  - [Sharing images](#sharing-images)
    - [Pushing images to Docker hub](#pushing-images-to-docker-hub)
    - [Pulling images from Docker hub](#pulling-images-from-docker-hub)
- [Managing data and working with volumes](#managing-data-and-working-with-volumes)
  - [Data categories](#data-categories)
    - [Analyzing a real-world application](#analyzing-a-real-world-application)
  - [Volumes](#volumes)
    - [How not to use volumes](#how-not-to-use-volumes)
    - [Named volumes](#named-volumes)
  - [Bind mounts](#bind-mounts)
  - [Arguments and Environment variables](#arguments-and-environment-variables)
- [Networking cross-container communication](#networking-cross-container-communication)
  - [Three types of container communication](#three-types-of-container-communication)
    - [Container-www connection](#container-www-connection)
    - [Container-localhost connection](#container-localhost-connection)
    - [Container-container connection](#container-container-connection)
      - [Docker networks](#docker-networks)
      - [Final considerations](#final-considerations)
- [Building multi-container applications](#building-multi-container-applications)
  - [Dockerizing the database](#dockerizing-the-database)
    - [Implementing additional requirements](#implementing-additional-requirements)
  - [Dockerizing the backend app](#dockerizing-the-backend-app)
    - [Implementing additional requirements](#implementing-additional-requirements-1)
  - [Dockerizing the frontend](#dockerizing-the-frontend)
    - [Implementing additional requirements](#implementing-additional-requirements-2)
  - [Adding Docker network](#adding-docker-network)
  - [Some final considerations](#some-final-considerations)
- [Docker compose: multi-container orchestration](#docker-compose-multi-container-orchestration)
  - [What is Docker compose?](#what-is-docker-compose)
  - [Creating a Docker compose file](#creating-a-docker-compose-file)
    - [`version`](#version)
    - [`services`](#services)
    - [Configuring the database service](#configuring-the-database-service)
    - [Configuring the backend service](#configuring-the-backend-service)
    - [Configuring the frontend service](#configuring-the-frontend-service)
  - [Some final considerations](#some-final-considerations-1)
    - [The `--build` flag on Docker compose](#the---build-flag-on-docker-compose)
    - [Container names by Docker compose](#container-names-by-docker-compose)
  - [Docker compose up and down](#docker-compose-up-and-down)
  - [Fresh-clearing all Docker system](#fresh-clearing-all-docker-system)
  - [Opening a shell inside a container](#opening-a-shell-inside-a-container)
  - [Ispect containers using a docker network](#ispect-containers-using-a-docker-network)
  - [Inspecting volumes](#inspecting-volumes)
  - [Filtering containers using a given volume](#filtering-containers-using-a-given-volume)
  - [List containers of a given compose](#list-containers-of-a-given-compose)
- [Utility containers and executing commands in containers](#utility-containers-and-executing-commands-in-containers)
  - [Why use utility conatiners](#why-use-utility-conatiners)
  - [Different ways of running commands in conatiners](#different-ways-of-running-commands-in-conatiners)
  - [Building a utility container](#building-a-utility-container)
  - [Utilizing `ENTRYPOINT`](#utilizing-entrypoint)
    - [Using Docker compose](#using-docker-compose)
- [Deploying Docker containers](#deploying-docker-containers)
  - [From development to production](#from-development-to-production)
    - [Things to watch out for](#things-to-watch-out-for)
  - [Deployment process and providers](#deployment-process-and-providers)
  - [Example: Deploy to AWS EC2 (DIY approach)](#example-deploy-to-aws-ec2-diy-approach)
    - [Bind mounts in production](#bind-mounts-in-production)
    - [Introducing AWS and EC2](#introducing-aws-and-ec2)
      - [Connecting to an EC2 instance](#connecting-to-an-ec2-instance)
        - [Select an AMI](#select-an-ami)
        - [Select an instance type](#select-an-instance-type)
        - [Configure instance Details](#configure-instance-details)
        - [Review instance launch](#review-instance-launch)
      - [Installing Docker](#installing-docker)
      - [Pushing the local image to the cloud](#pushing-the-local-image-to-the-cloud)
      - [Running and publishing the app](#running-and-publishing-the-app)
      - [Managing and updating the conatiner image](#managing-and-updating-the-conatiner-image)
        - [Terminating an instance](#terminating-an-instance)
        - [Disadvantages of DIY approach](#disadvantages-of-diy-approach)
  - [From manual deployment (DIY) to managed services](#from-manual-deployment-diy-to-managed-services)
  - [Example: Deploy to AWS ECS](#example-deploy-to-aws-ecs)
    - [Container definition](#container-definition)
      - [Multiple container definition](#multiple-container-definition)
    - [Task definition](#task-definition)
    - [Service definition](#service-definition)
    - [Cluster configuration](#cluster-configuration)
- [Getting started with Kubernetes](#getting-started-with-kubernetes)
  - [Problems with manual deployment](#problems-with-manual-deployment)
  - [Why Kubernetes?](#why-kubernetes)
  - [What is Kubernetes?](#what-is-kubernetes)
- [Modyfing Docker registry URL](#modyfing-docker-registry-url)
- [Troubleshoot deployment with Docker](#troubleshoot-deployment-with-docker)
  - [Docker cannot resolve metadata for an image](#docker-cannot-resolve-metadata-for-an-image)
    - [First Thing to Check](#first-thing-to-check)
    - [Another Important Issue: BuildKit](#another-important-issue-buildkit)
    - [Quick Test](#quick-test)
    - [Easiest Fix: Disable BuildKit](#easiest-fix-disable-buildkit)
    - [Better Solution: Pre-pull the Base Image](#better-solution-pre-pull-the-base-image)
    - [Another Good Solution: Use a Different Mirror](#another-good-solution-use-a-different-mirror)
      - [Huawei Cloud](#huawei-cloud)
      - [Aliyun](#aliyun)
      - [DaoCloud](#daocloud)
    - [Another Option: Use a Different Base Image](#another-option-use-a-different-base-image)
  - [Entryfile problem](#entryfile-problem)
  - [Getting into a container with terminal](#getting-into-a-container-with-terminal)
- [Docker Swarm](#docker-swarm)
  - [**1. The problem Docker Swarm solves**](#1-the-problem-docker-swarm-solves)
  - [**2. What is container orchestration?**](#2-what-is-container-orchestration)
  - [**3. How Docker Swarm works**](#3-how-docker-swarm-works)
    - [**Manager nodes**](#manager-nodes)
    - [**Worker nodes**](#worker-nodes)
  - [**4. Important Docker Swarm concepts**](#4-important-docker-swarm-concepts)
  - [**5. Let's actually use Docker Swarm**](#5-lets-actually-use-docker-swarm)
    - [**Step 1: Initialize a Swarm**](#step-1-initialize-a-swarm)
    - [**Step 2: Create a service**](#step-2-create-a-service)
    - [**Step 3: Inspect the service**](#step-3-inspect-the-service)
    - [**Step 4: Scale the service**](#step-4-scale-the-service)
    - [**Step 5: Update the service**](#step-5-update-the-service)
    - [**Step 6: Remove the service**](#step-6-remove-the-service)
  - [**6. Docker Swarm vs Docker Compose**](#6-docker-swarm-vs-docker-compose)
  - [**7. Docker Swarm vs Kubernetes**](#7-docker-swarm-vs-kubernetes)
  - [**8. When should you learn Docker Swarm?**](#8-when-should-you-learn-docker-swarm)

# What is Docker?

It is a container technology, a tool for creating and managing containers. But what is a container?

In software development, a container is a standardized unit of software, it is a package of code along with dependencies and tools that are needed to run that code. For instance, if you are building a NodeJS application, with a container built with Docker you could have your application source code in that container as well as the NodeJS runtime and any other tools that are needed to run your code. The key feature of a container is that **the same container always yields the exact same application and execution behavior**, no matter where or by whom it might be executed.

Containers are self-contained and isolated. Things inside one container don't get mixed up with things in another container. This container can be shipped anywhere.

Docker is just a tool for building these containers. Today, container support is built into modern operating systems and Docker can be installed on nearly all of them.

Docker simplifies the creation and management of containers. You don't need Docker to create containers, but it really makes it easy for us to do so.

# Why Docker and containers?

There is one important question to answer: Why would we want **independant, standardized application packages**?

1. We almost always have different development and production environments. Take a NodeJS application as an example. In this application you wrote some code that requires NodeJS version 14.3 to run successfully. You might have this version installed on your local machine, but if you then take this application and deploy it to a remote machine or a server where it should be hosted, then on that server you might have an older version of NodeJS installed. This will break your code. It won't work there, although it works fine on your machine. So having the same exact development environment as in production can be worth a lot. This is what Docker and containers can help you with.
2. You might work on a team or company. Maybe you, as a member of this team, have not worked with NodeJS for rather a long time and you didn't need to update your NodeJS version. However, if you are going to collaborate with your team on that NodeJS project, you should have the exact same environment as your teammates. It should be easy to share a common development environment and setup.
3. Even if you are working on your own, Docker and containers can help you a lot. If you have multiple projects, you might endup with clashing versions. One project uses Python version 2, and another project uses another version. This means that when you want to work on each project, you have install the proper version of Python. That does not make sense! When switching between projects, tools used in one project should not clash with tools of another project.

With containers, we utililze built-in OS container support. Then we run a tool called the Docker engine on top of it. Based on the Docker engine we can start our containers. These containers don't include a whole operating system inside of them. They are very light-weight and optimized.

The good thing with containers is that you can configure and describe them with a configuration file. You can then share this file with others so they can recreate the container, or you can also build the container into something called an `image` and share that image with others to ensure that they are also able to run your project in the same environment.

# Docker desktop and toolbox

You need to install Docker on your OS to be able to work with containers. There are different installation manuals depending on your operating system.

> Linux natively supports Docker engine and you can directly install the engine on this OS. Docker Desktop and Docker Toolbox are tools that help you bring Docker to life on non-Linux operating systems.

# Docker tools and building blocks

1. Docker engine
2. Docker desktop
3. Docker hub: a service that allows us to host our images in the cloud so we can easily share them with other poeple and other projects.
4. Docker compose: a tool that builds up on Docker making managing more complex multi-container projects easier.

# Creating a simple container

You are now provided with the source code of a NodeJS project and you want to run it on your local machine. To do this without Docker and containers, you would have to go to NodeJS website, install NodeJS, and then in the terminal running at the project directory, using this command:

```
npm install
node app.mjs
```

But with Docker, everything is going to be different. We would like to run this code in a container. To do that, we first need to create an **image**, because **containers** are always based on images.

To create an image, you should create a file in the root directory of the project and name it `Dockerfile`. In this file, you should describe how your container in the end should be set up.

```Dockerfile
<!-- Dockerfile -->
FROM node:14-alpine

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

EXPOSE 3000

CMD [ "node", "app.mjs" ]
```

Details about this instruction file will be discussed later. The next step is to build the image using this command at the intergrated terminal of VS code:

```
docker build .
```

What happens now is that Docker will try to build the container based on the image file (Dockerfile) you provided. It will first try to get the Node runtime version 14. Then it will set up an image for a container to be launched with all the instructions being executed inside the image.

Finally after the build command is finished executing, Docker will give you the ID of the image file that is created. You can then use this ID in the terminal and run a container based on it.

> You need to publish the port that you have described for your container, on which your application is going to listen. This is done using the `-p` flag. Otherwise, by default, there is no connection between our local machine's operating system and the container. The container exposes port `3000` and you would most probably like your local machine's `3000` port to connect to the containers port. So it would be a `-p 3000:3000` in the command.

```
docker run -p 3000:3000 <image-id>-<name>
```

> The name after the version could be `alpine` for light-weight node packages.

You can now go to `localhost:3000` route in your browser and see the application running. You application is now running inside a container.

In order to stop the container you can open up another terminal session and use this command to list all the active containers:

```
docker ps
```

This will return all the information related to the active containers along with their randomly generated names. A list of active Docker containers is also visible in the Docker desktop applications, under `Containers` section.

Then to stop a specific container from running you can use the container's name in the `docker stop` command:

```
docker stop <container-name>
```

This might take a few seconds before the container is stopped.

In the rest of the course we are going to learn:

1. Fundamental concepts of images and containers
2. Data and volumes: learn how to manage data in containers and how to ensure that data persists if a container shuts down and restarted or removed in the middle.
3. Containers and networking: learn how multiple containers can communicate with each other. You might be building an application where you have Node REST API in one conatiner, and a ReactJS front-end in another container. You need to have these containers talk to each other.
4. Mutil-container projects
5. Docker-compose: makes managing containerized applications much easier.
6. Utility containers
7. Deploy docker containers (AWS)
8. Kubernetes: learning what problems Kubernetes solves.
9. Data and volumes in Kubernetes
10. Networking in Kubernetes
11. Deploying Kubernetes cluster

# Docker images and containers

We are going to learn 3 main parts:

1. Two core conecpts: images and containers
2. Using pre-built and custom images
3. Creating and managing containers

You learned that containers are small packages that contain both your application and the entire environment for running that application. It is a unit of software.

But when you work with Docker you also need to know about images, since images are the blueprints or templates for containers. It is actually the image that contains the code and the required tools to execute the code. It is the container that runs and executes the code.

These two concepts together allow us to create one image file, but run multiple containers on different machines or servers. So the image is that sharable package with all the instruction and all the code, and the container will be the concrete running instance of the image. This is the **core and fundamental concept** on which Docker is built.

## Using external (pre-built) images

In addition to creating your own images, you can use already existing (pre-built) images. You can get these images from Docker hub. You can find the Node Docker image which you can use to build a Node application.

You can use the official Node Docker image in general when working with Docker, but you can also especially use it right away to get started with images and containers here.

To do this you can open up the terminal, navigate to any directory, and run this command:

```
docker run node
```

This command will use the official Node image on Docker hub to create a container based on this image. Containers are the running instances of images. The node image contains the Node installation. Then you can run the image to run the application or simply run the Node interactive shell (REPL).

After the installation is complete, you see nothing special in the terminal. There is container currently running based on the image, but the container is not really doing much. Node is just a software and we can execute Node to get an interactive shell, but **by default, a container is isolated from the surrounding environment**. Just because an interactive shell is running inside of a container does not mean that this shell is exposed to us as a user. Nonetheless, this user was not created. The interactive shell exposed by Node, is not automatically exposed by the container to us. You can change this by using special flags on the `docker run` command.

```
docker run -it node
```

The `-it` flag tells Docker that we want to expose an interactive session from inside the container to our hosting machine. This way you will now enter the interactive Node terminal.

> It is important to note here that right now Node is not running on your machine. This is coming from the Node container, and the interesting fact about it is, again, you don't need to have a local installation of Node on your local machine to be able to run this container.

So we now understand that images are used behind the scenes to hold all the logic and the code that a container needs. Then we create instances (containers) of that image using the `docker run` command.

## Building your own image

Most of the times, you don't want to just download and run an image that gives you an interactive shell. Instead, typically you build up on those base images to create you own images. For instance, you can build up on the official Node image to then execute certain NodeJS code. This is a scenario where you need to build your own image because your exact application with your code does not exist on Docker hub, unless you share it there.

Let's take a dummy NodeJS project that we want to run in a Docker container. This project containes a `package.json` file which describes the Node application. This file has nothing to do with Docker, but specifies the dependencies that our application needs to execute. If you want to run this application locally, you would have to install NodeJS on your local machine. Then in a terminal openned in your project directory, you can use the `npm install` command to install the project dependencies, and finally use `node server.js` to run the application.

So what? are you going to install separate programming language engines and runtimes on your machine anytime you are going to work on a new project? It doesn't make sense. So let's see how we can create our own image that uses the base NodeJS official image.

First, you need to create a file called `Dockerfile` in the root directory of your project.

> In order for VS Code to be able to help you in writing the contents of the Dockerfile

The `Dockerfile` will contain the instructions for Docker to build our image. Typically, you start this file with the `FROM` command. This command allows you to build your own image up on another base image. This command tells Docker that you want to start by pulling in the `node` image to create your own image.

```Dockerfile
FROM node
```

The image that you write for the `FROM` command, would be located either on your local machine or on Docker hub. If you have previously executed a container based on this same image, it would exist on your local machine. Whenever you execute a container based on some base image, that image is downloaded and cached locally by Docker.

As for the next step, you would like to tell Docker which files that exist in your local project directory, should go into the image. For this, you can use the `COPY` command. The copy command receives two paths as arguments. First path is the source path, the path outside the image on your machine, where the files that should be copied into the image exist. Writing `.` for this path would tell Docker to find all the folders, files and sub-folders at the same directory where the Dockerfile is located (excluding the Dockerfile itself); most probably the root directory of your local project. The second path, the destination path argument specifies the directory inside the image where those files should be stored.

> Every image has its own internal file system, totally detached from your local file system. It is a good practice not to set the root directory of the image as the destination path. It is better to send files to a particular folder under the root directory of the image file system. You can call this folder anything you want, for example `/app`. Note that this folder will be created inside the image file system if does not already exist.

```Dockerfile
FROM node

COPY . /app
```

As for the next step, you would need to run `npm install` command. For a Dockerfile this would have to be written as `RUN npm install`. This is to install the application's dependencies based on the instructions provided by the `package.json` file. However, this command runs at the image file's **working directory**. The image's default working directory is the image's root directory, but it actually must run at the directory where the project files are located and that is the `/app`. So we would have to chanage the image's working directory beforehand. This should be done right after the `FROM` command. This would change all the commands location

> With this change, you can also update the `COPY` command and change it's second path argument to `.`. However, it is optional. Some prefer to keep the code more readable.

```Dockerfile
FROM node

WORKDIR /app

COPY . /app

RUN npm install
```

Finally, you would want to run your server. Without Docker, that would mean that you have to use the `node server.js` in the terminal at the root directory of your project. But it does not mean that your can use `RUN node server.js` in the Dockerfile also. It is incorrect, because this command would run when the image is being built. All of the commands written inside the Dockerfile are instructions for Docker for setting up the image. The image, is the template for the container. The image is not what you run in the end. You run a container based on an image. You would like to run your server file inside a container, not inside an image. This would make it so that if you run multiple containers, multiple server files would have to be started, not just one server file in the image. So instead of `RUN` command, you would have to use the `CMD` command in the Dockerfile as below. The `CMD` command would not run when the image is being created, but only when a container is started based on the image. For `CMD` command, the syntax is a bit different:

```Dockerfile
FROM node

WORKDIR /app

COPY . /app

RUN npm install

CMD ["node", "server.js"]
```

Now if you try to run Docker and build the container based on this image, you would not yet be able to see your application. If you take a look at the server file of the project, when the server is working, it listens on port `80`. But when this server is running inside a container, it is fully isolated from its environment. The container should also expose this port so that we would be able to access the server file. To do this, you can use the `EXPOSE` command before the `CMD` command.

```Dockerfile
FROM node:14-alpine

WORKDIR /app

COPY . /app

RUN npm install

EXPOSE 80

CMD ["node", "server.js"]
```

This is the final setup for the image file. Let's now see how we can use and run it.

## Running a container based on your image

In order to run a conatiner based on your image file (Dockerfile), you are going to use the terminal at the root directory of your local project:

```
docker build .
```

The `.` at the end of this command tells Docker where it can find the Dockerfile. Dot means that the Dockerfile is located in the same directory where the terminal is running. You can see the output log as:

```
[1/4] FROM docker.io/library/node:14-alpine@sha256:434215b487a329c9e867202ff89e704d3a75e554822e07f3e0c0f9e606121b33

CACHED [2/4] WORKDIR /app

[3/4] COPY . /app

[4/4] RUN npm install
```

You can then use this command in the same terminal to run the built container:

```
docker run <image-id>
```

The project will run along with its sever file. But you see that you still cannot access the server on port `localhost:80`. Why? You have `EXPOSE 80` command in your Dockerfile, but this is only for documentation purposes. It does not really do anything. It is a good practice to add it to your Dockerfile, but you need to do more. In the `docker run` command, you have to specify on which port of your local machine you need access provided to the server inside the container. That is done by the `-p` flag. The `-p` flag receives 2 port numbers: first, the port number on your local machine from which you are going to access the container, and second, the port number that the container should expose from the server file running inside it. So the flag would be `-p 3000:80`.

Let's first stop the running container. To do this you can open another terminal at the same directory and use `docker ps` command to observe which container you need to stop right now. You want the running container's name. Then you can use this command to stop the running container. It will a few seconds.

```
docker stop <conatiner-name>
```

Then use this command to run the container:

```
docker run -p 3000:80 <image-id>
```

You can now access the server inside the running container using `localhost:3000` on your machine in a browser.

## Images are read-only

Images are read-only. Why it matters? Let's say you previously executed a container of your project on your machine, you stopped it, and now you are editing your code. You run your container again, but your don't see your last changes reflected in this newly executed container! So you changed you code, and restarted your container, so why aren't the changes showing up? To understand this you have to understand how images work.

Remember that your applications source code were copied into the `/app` folder in your container's file system. This was done by the `COPY . /app` command. This copy was a snapshot of your code at the time of copying. Now after you edit your source code, you need to rebuild your image to have your updated source code copied into the image. We will find out an elegant and faster way of doing this. So, images are read-only.

For now, to fix this problem, you can rebuild your image using the `docker build .` command again. Then run your container like before, with the new image ID.

## Image layers

Images are layer-based. When you build or re-build an image, only the instructions that have changed, along with all the instructions after them are re-evaluated.

So if you run a container based on your current image, stop the container, implement NO change, and try to rebuild the image, you will see that the image creation process is done superfast, because Docker understands that nothing has changed. So it uses everything from **cache** instead of doind them all again.

This is called a **layer-based architecture**. Each instruction in your image file is a layer. An image is based on multiple layers of instruction. When you run a conatiner based on the image, this container adds an extra layer on top of the image which is the `CMD` instruction that runs the application. Apart from this final layer, all other layers that relate originally to the image file instructions, are only re-evaluated if Docker detects a change in them.

For instance, just like the example from the previous section, if you change your source code and rebuild the image, Docker would take the `node:14-alpine` image from cache since that didn't change. But the command after that, which is the `COPY` command will be re-executed since it has changed because of the change you implemented in the source code. Also, all the commands after the copying will be re-executed, because cannot know if they will return same or different results based on the change in the source code. So if one layer is changed, all subsequent layers are re-executed.

### One important optimization potential

Imagine that you have only altered your source code and for this change, you have not added any dependencies to your project. This means that for running the application, you don't need to run the `npm install` command. But how would you tell Docker not to re-execute this command layer?

After setting up the `WORKDIR` of your image to `/app`, if you `COPY` the `package.json` file to the working directory, then `RUN npm install`, and only after that, implement `COPY . /app`, Docker could understand when it should run `npm install` and when not.

```Dockerfile
FROM node:14-alpine

WORKDIR /app

COPY package.json /app

RUN npm install

COPY . /app

EXPOSE 80

CMD ["node", "server.js"]
```

## Managing images and containers

Let's focus on core configuration features on images built into Docker:

1. Images can be **tagged**: naming the images
2. Images can be **listed**: list images created in the past
3. Images can be **analyzed**: to inspect images
4. Images can be **removed**

Let's also learn about containers:

1. Containers can be **named**
2. Containers can be **configured in detail**
3. Containers can be **listed**
4. Containers can be **removed**

> Remember that on any Docker command you can add `--help` to see all available options.

### Stopping and restarting containers

To list all the running container you can use this command:

```
docker ps
```

To list all the containers no matter if they are running or stopped, you can use this command:

```
docker ps -a
```

You can restart a stopped containerl. You don't always need to run a new container. With `docker run` you create a new container. Sometimes you don't want to create a new container. If nothing has changed about your image (dependencies and source code and other settings), you don't need to create a new container. You can simply restart an existing container. To do this you can observe stopped containers using the `docker ps -a` command. To start an already existing container which is currently stopped:

```
docker start <container-name>
```

> Staring a container this way would not freeze your current terminal session. Instead, it gets back to activate your terminal. But the application is running and your server is up. To know more about this status, go to the next section ([Attached and detached containers](#attached-and-detached-containers)).

> You can also use the `--help` on the `docker ps` command to see all available options on it.

### Attached and detached containers

You saw re-running a prevsiouly stopped container will not freeze the terminal session while also running the container. However, when you use `docker run` command, your terminal is blocked while the container is running. What happens in these situations?

This is known as being in **Attached mode** or **Detached mode**. The status you get into with `docker start` is detached mode, while the status with `docker run` is attached mode. You can configure Docker's attached or detached behavior. How are they different and why do they matter?

To understand this, let's take a look at the route handler defined in the server file:

```js
app.post("/store-goal", (req, res) => {
  const enteredGoal = req.body.goal;
  console.log(enteredGoal);
  userGoal = enteredGoal;
  res.redirect("/");
});
```

There is a `console.log` command which is executed whenever a goal is posted. However this log will only appear in the terminal that is in the attached mode, connected to the process that is running by the `docker run` command. In the other terminal connected to the process that is running by `docker start`, the terminal is in detached mode and the log does not appear. Being **attached** means that we are listening to the output of a container.

This might or might not be what you want. You might want to run a conatiner using the `docker run` command, and yet you want to remain in detached mode. You can do this using the `-d` flag on the command.

```
docker run -p 80:8000 -d <image-id>
```

The advantage of detached mode is that you can continue using the same terminal. However, if you still want to look into your running container, you can do it in 2 ways. One way is to use the `docker attach` command along with the container's name.

```
docker attach <container-name>
```

This will attach you to the container from this point on.

Another thing you can do is to print the container's logs using the `docker logs` command along with the container's name.

```
docker logs <conatiner-name>
```

This will print out all the logs that have been generated by the application ever since the container was started. Additionally, if you add the `--follow` or `-f` flag to the command, not only all the logs will be printed out, but also the terminal will enter attached mode and keep listening for the container's output logs.

### Entering interactive mode

Up to this point we have always used Docker for an example project engaged with web development, running a web server, and other processes dealing with incoming requests and stuff. That really is the main selling point of Docker, but it is not all it is used for. Docker works pretty well with other scenarios.

We are now going to use Docker for a Python application that does not in any way rely on a web server or anything like that. This project example is going to take just two user inputs, and print something based on the user inputs.

Again to run this Python application you can install Python on your local machine, but with Docker you don't need to do it. You can run the application inside its own container. And not just that, we also want to see how attached and detached terminals are considered here with this example project. The attached and detached concepts play a more important role in this example since the application needs the user to interact with it. Running the app simply in the backrgound does not work.

Let's first Dockerize the project. Again, let's create a Dockerfile in the root directory of the project.

```Dockerfile
FROM python

WORKDIR /app

COPY . /app

CMD ["python", "rng.py"]
```

Then run the `docker build` command in a terminal session running at the root directory of your local project.

```
docker build .
```

Wait until everything is fetched and the image is created. Then to run a container based on this image, you can again use the `docker run` command. However, since there is no networking matter going on here, you don't need to expose ports and connect to them. But running the command like the one below will return with an error and you will not be able to interact with the application.

```
docker run <image-id>
```

It is true that `docker run` command will keep you attached to the container, so you can listen to outputs printed by the container, but you are not attached to the container in the sense of being able to interact with it. To solve this problem, you can use two flags with this command:

1. `--interactive` or `-i`: This will keep the Standard Input (STDIN) open even if not attached to the container. So you will be able to insert inputs to the container.
2. `--tty` or `-t`: Allocates a pseudo-TTY, meaning that it creates a terminal.

Combining the two flags, we will be able to input something to the container, and we will also have a terminal exposed by the container which is where we enter the input.

> The two flags can be combined into one flag with `-it` syntax.

```
docker run -it <image-id>
```

This will no longer crash in error. It will wait for your input based on the application logic. Once the program is finished executing its logics, the container terminates its process and is no longer live. If you restart the container with its name and the `docker start` command, you will enter detached mode while the container is running. You will not be able to communicate with the running container. How to solve this? There are 2 ways.

You can stop and restart the container using the `-a` flag:

```
docker start -a <container name>
```

However, this will cause the progarm to behave strangly in respect to the its input receiving logic. It is not right. The other way to go is to combine the `-a` flag and `-i` flag.

```
docker start -ai <container-name>
```

This will run the container in the correct interactive and attached mode. This example makes it clear that the attached mode is not just needed for projects where we need to listen to container's outputs, but it is essentially necessary for applications that need to establish interactions through a terminal session. Docker is not just about web servers, web applications and long-running processes. Docker is also about Dockerizing simple utility applications, which needs inputs and produces some outputs.

### Executing commands inside a conatainer

Imagine you are running a PostgreSQL instance using docker compose, and now you want to connect to that container and run some SQL commands. You would have to use `docker exec` command in order to be able to execute any given command in a given container. For this example, this is the way to go:

```
docker exec -it <container-name> psql -U postgres
```

Notice that:

- `-it` will get you an interactive terminal
- `psql -U postgres` is the command that you would want to execute in the container so as to give you access to postgresql command line interface. `postgres` is the PotsgreSQL super user username.

### Deleting images and containers

As you use Docker and create images and start and stop running containers, you might very well end up with a long list of containers and images on your machine. It is a good idea to clean up from time to time to remove containers that you don't need anymore.

You can remove containers using the `docker rm` command. You can insert multiple container names after this command, each separated by a space from the next, and you will remove them all by one command:

```
docker rm <container-name> <container-name> <container-name>
```

> You cannot use this command to remove a currently running container. This will return with an error. You first need to stop a running container.

We will discover a more elegant way of removing containers that are no longer needed.

Remember you can observe the list of containers on your machine using the `docker ps` command? Well, you can also observe the list of the images existing on your machine by using this command:

```
docker images
```

To remove images from your local machine, you can use this command, for which you can also insert multiple image IDs to remove them in one go.

```
docker rmi <image-id> <image-id> <image-id>
```

> You can only delete images if they are not being used by any running or stopped container. If there is a container that uses an image even if the container is stopped, you first need to remove the container in order to be able to remove the image.

To remove all the images that are not being used by running containers (only running containers?) at the moment, you can use this command:

```
docker image prune
```

#### Removing stopped containers automatically

If you want to run a container but also remove it once it has stopped, you can use the `--rm` flag on the `docker run` command.

```
docker run -p 3000:80 --rm <image-id>
```

Using this command makes sense especially if your container contains a Node server application, where you only stop your container if your code changed, which means that you also need to rebuild your image and start a new container anyway.

## A look behind the scenes: inspecting images

An image contains an application's code and its environment. This is the reason why an image file is usually rethar large in size. The container that runs based on this image file is not that big in size. It is just an extra thin layer above the image. Multiple containers running based on the same image, will share and use the code inside that single image, they will not get their own instance of the code.

If you want to inspect deeper into an image file, you can use this command along with the image ID:

```
docker image inspect <image-id>
```

This returns with a long record of information about the image.

## Copying files into and from a container

You know how to look into an image. But what if you want to look into a container? And not just looking into it, but also add something to or extract something from it.

The `docker cp` command allows you to copy files or folders into a running container or out of a running container. Let's create a folder called `dummy` in the root directory of your project. Then create simple text file `test.txt` in it and write `hello!`.

This file is located on your local machine. It is not inside the container. To copy this file into a running container you can use this command:

```
docker cp dummy/. <container-name>:/test
```

The `docker cp` command receives two arguments: first, the source path from where some files are going to be copied, and second, the destination path inside the container where the files will be copied to.

> The source path in the `docker cp` command can refer to a particular file located inside a folder using this syntax: `dummy/test.txt` or it can refer to everything inside a folder with this syntax: `dummy/.`.

Now how can you confirm that the copying is really executed? You can delete the `test.txt` file and use the copy command with reversed source and destination paths in the syntax:

```
docker cp <container-name>:/test dummy
```

Execute the command and you will see that the text file you just deleted is brought back to your local directory. It is coming from the container. But how is this command useful in any way? There are a couple of things you can do with it:

1. It allows you to add something to a container without restarting the container and rebuilding the image. Let's say you are developing your source code. Normally, you would want to rebuild your image because of that, and restart the container. However, you can also just copy the changed code to the container. But this is not something you do typically because it is very prune to error. You might very easily forget to copy one or more files, and you will end up with an application that behaves strangely. You will learn a better way of updating code in a container without rebuilding the image later...
2. Updating configuration files for a web server which you want to change.
3. Copying something out of a container. If your container generates a bunch of log files, you could use the command to copy these log files to your local machine so you can read them there.

## Naming and tagging containers and images

Up until now, you have always used an ID when you need to refer to an image. You can tag an image and refer to that image by its tag. When you create your own images, they will appear in `docker images` returned list with `REPOSITORY` and `TAG` columns holding `<none>` as value. Also, when you run a conatiner based on an image, the created container gets a randomly generated name.

You can manually give tags to your images. You can manually assign names to your containers. Let's start with containers. You can give containers your custom name using the `--name` flag on the `docker run` command:

```
docker run -p 80:3000 --rm -d --name goalsapp 4f382e3a7047
```

Then you can stop this container with the name that you already know about:

```
docker stop goalsapp
```

For images, when you create them using the `docker build .` command, they are given a randomly generated ID. You can also tag images. It works similar to names for containers. However, an image tag consists of 2 parts:

1. Name: repository of your image, acting as a group name if you are going to have different, more specialized images (determined by tags).
2. Tag: the tag name is separated from the repository name by a `:`.

Why an image tag should consist of 2 parts? Because of a simple reason: With the name part, you can create a group of images. For example, the NodeJS image tag can be `node:14`. For public pre-built images existing on Docker hub, you can go to their page to see which tags are supported.

To specify a tag for an image that you are going to create, you can use the `-t` flag along with the tag on the `docker build` command:

```
docker build -t goals:latest .
```

You can now run a container based on this image using this command:

```
docker run -p 80:3000 --rm -d --name goalsapp <image-tag>
docker run -p 80:3000 --rm -d --name goalsapp goals:latest
```

## Sharing images

You can share your images and containers with others. This 'others' could be other members of your team, or servers on which you want to deploy your containers. We well talk about deployment later.

Everyone who has an image, can create containers based on the image. So you don't really share containers, but you share images with other people.

### Pushing images to Docker hub

When it comes to sharing images you have 2 ways of doing it:

1. You can share the Dockerfile. If you have the Dockerfile and the source code of an application you can build your own image (using `docker build .`) and use it to run a container. This is not happening when you are basing your image on, for example, the Node official image. You are not downloading the Node's Dockerfile.
2. You can share a built image. This way the image can be downloaded and a conatiner can be executed instantly; no build step required. This is how you typically share images with other people. To share Docker images, you can push them to Docker hub or any private registry of your choice. To do this you can push and pull images by using these commands:

```
docker push <image-name>
docker pull <image-name>
```

For example, if you want to share your Node example project, you can go to Docker hub and create a new empty repository. You should then establish a link between the remote repository on Docker hub and your local Docker system. To do this, your image name should consist of two parts:

1. Your Docker hub username followed by a `/`
2. The repository name you created on Docker hub

So you would have to build an image with this name for example:

```
omidarmat/node-hello-world
```

So you can either build your image and give it the proper name using the `-t` flag on `docker build` command. Or you can observe your previously created images and take the one that you want to push, rename or tag it with the proper name using the `docker tag` command. This command takes first, the image tag that already exists on your machine, and second, the image tag or name that you want to give it.

```
docker tag goals:latest omidarmat/node-hello-world
```

This would essentially create a clone from the image that exists on your machine.

> You can also optionally provide a tag with `:` for the new image name.

Then you can push this image using the `docker push` command.

```
docker push omidarmat/node-hello-world
```

However, this command might return with an 'Access denied' error. Your local Docker system does not know if you are in any way related to the remote repository to which you are pushing. So you would have to log in first.

```
docker login
```

This will then ask you for your `Username`. (omidarmat)

Then you will be asked for your `Password`.

> You might not need to do this login process if you logged in to Docker hub via Github.

Finally, you can push your image to Docker hub using the `docker push` command.

### Pulling images from Docker hub

To simulate using your shared image by others, go on and remove all the images on your local machine using this command:

```
docker image prune -a
```

Let's now download the image that you pushed in the previous section.

```
docker pull omidarmat/node-hello-world
```

You will see in the process logs that Docker will, by default, use the `latest` tag on this image.

> Pulling public images from Docker hub does not require you to be logged in.

You can ignore using the `docker pull` command to download an image and then run a conainer based on it. You can directly use `docker run` command with the image's name. Docker will first look into your machine and if it does not find an image with the given name, it will automatically go to Dockerhub and grab the image and pull it on to your system, and then it will run a container based on it. So you could simply write this even if the image does not exist on your machine:

```
docker run omidarmat/node-hello-world
```

> If you have an image with the same name on your machine, Docker will not check if your local image is up-to-date and in sync with the latest version of the image available on Docker hub. In this case, you would have to first get the updated image using `docker pull` and then run your container on it.

# Managing data and working with volumes

You have now learned about images and containers. Now you are going to learn how to manage your data inside images and containers. Of course, we already had data in our images and containers up to this point, for example, the code. But turns out that there are different kinds of data. We will face problems with the other kinds of data.

So you are going to learn how images and containers can **manage data** in different ways and how you can connect to different folders. You will specifically learn about the concept of **volumes**. You are also going to learn about **arguments** and **environment variables**, and see how you can use them in images and containers.

## Data categories

There are different kinds of data:

1. Application: code and environment which is written and provided by you (as developer) and added to an image and container during the `build` phase. Once this data is added to the image, it is fixed and cannot be changed; images are **read-only**. So this data is only stored in an image.
2. Temporary application data: this is mainly application user inputs. This data is fetched and produced during the time that the container is running. It is stored in memory or temporary files. This kind of data is **dynamic** and changing (**read-write**), and it is also cleared regularly. So this data is stored in the container.
3. Permanent application data: this can be user accounts stored typically in a database. This kind of data needs to persist. This kind of data is fetched and produced during the time that the container is running. It is stored in files or a database. This data must not be lost if the container stops or restarts. This is also a **read-write** data, it should be permanent and it is stored in **containers** with the help of **volumes**. Volumes is a key concept built into Docker.

Here is a summary table:

![docker](/images/docker/docker-01.jpg)

### Analyzing a real-world application

This example project is about a NodeJS server file that receives user feedback and store it. You can Dockerize the application and run it by creating this Dockerfile in the projects root directory:

```Dockerfile
FROM node:14-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 80
CMD ["node", "server.js"]
```

You can then build your image and give it a name:

```
docker build -t feedback-node .
```

Then you can run a container based on it:

```
docker run -p 3000:80 -d --name feedback-app --rm feedback-node
```

When this applications, you can submit a feedback to it. This will store your feedback in the `feedbacks` path in a `txt` file named by the title of your feedback. So if you submit a feedback with the title _Awesome_, you can access that feedback on `localhost:3000/feedback/awesome.txt`. However, you will not be able to see this file on your local project's `feedback` folder. Why? This data is stored in the container's file system, not on your local machine's file system. The container has the structure of your local project's file system (because of `COPY . .` command), but everything is now happening inside the container, and therefore files fetched by the running container are stored in the container's file system and not leaked outside. Now if you stop this container, because of the `--rm` flag in it running command, it will be removed and therefore all the data stored in it will also be removed. But if you stop a container, not remove it, run it again and you will still have that data inside your container.

> Reminder: The same kind of thing happens when you change something in your source code and, by default, the container will not reflect that until the image is rebuilt with the new source code.

So it is very important to review and keep in mind: **THERE IS NO CONNECTION BETWEEN YOUR IMAGE/CONTAINER AND YOUR LOCAL FILE SYSTEM. YOU INITIALIZE THE IMAGE ONCE, YOU COPY A SNAPSHOT OF YOUR FILES TO THE IMAGE, BUT THEREAFTER THERE IS NO CONNECTION BETWEEN THEM.**

So the main problem is that when a container is removed, all data stored on it while running, will be removed with it. However, in reality you are going to remove containers quite a bit, but you also don't want to lose that data. What is the solution? Let's learn about Docker **volumes**.

## Volumes

Volumes help us with persisting data. But let's understand what volumes are and how they work.

Volumes are folders on your host machine - your computer (not in the container, not in the image) - which are mounted - meaning that is made available or mapped - into containers. You make Docker aware of volumes and they will be mapped to folders inside a container. Changes in either of these folders will be reflected in the other one.

> This is different from the `COPY . .` command result. The copy instruction takes just a snapshot from your local file system and put it inside a container.

Because of this mechanism, volumes allow you to persist data. Volumes persist and continue to exist even if a container is shut down and removed. If you add a volume to a container, the volume will not be removed when its container is removed. Containers can write data to and read data from volumes.

### How not to use volumes

One of the easiest ways of adding a volume is to add a instruction to the Dockerfile. You can use the `VOLUME` command. This command takes in an array of strings, which specify the different paths inside a container file system.

In the example project, we store feedback text files inside the `feedback` folder inside the container. So since the working directory of the container is the `/app` folder, the feedback folder would have to be referred to by `/app/feedback`:

```Dockerfile
FROM node:14-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 80
VOLUME ["/app/feedback"]
CMD ["node", "server.js"]
```

The path inserted into the `VOLUME` command refers to the **container's** file system. How can you control the destination path on your local machine? We can control it or we can let Docker control it. In this example, we will let Docker do it. So you can now rebuild your image with this Dockerfile and run a container on it:

```
docker build -t feedback-node:volumus .
docker run -d -p 3000:80 --rm --name feedback-app feedback-node:volumus
```

You can now access the app on `localhost:3000` and submit an entry. However, if you stop and remove this container, and run another container on the same image, you will see that you lost the data again! So how is this `VOLUME` thing helping us preserving the data?

### Named volumes

With Docker we have two external data storage mechanisms: **Volumes** and **Bind mounts**. Let's focus on volumes now.

There are two types of volumes. Currently, we are using **anonymous** volumes. We also have **named** volumes. In both cases, Docker sets up some folder and path on your local machine (you don't know where when it is anonymous), and the only way for us to get access to these volumes is with the help of `docker volume ls` command. Using it right now will return a table with one single volume with an encrypted name, because we didn't give a name to the volume. Note that this volume is there as long as your container is existent. If you remove the container, you will lose this volume.

Now let's go for named volumes. Both anonymous and named volumes share one key concept (also in common with mounts). As a reminder, a volume is a defined path in the container that is mapped to some specific path on your local machine. For instance, `/some-path` on your local machine is mapped to `/app/data` on the container. This helpful, but if only the volumes could survive container deletions. The good news is that, with named volumes, that can happen. Named volumes survive container terminations. **Therefore, named volumes are great for data that should be persistent, but which you don't need to edit directly.**

You cannot create a named volume inside a Dockerfile. So you can safely remove the `VOLUME` command. Instead, you need to create a named volume when you create a container. To do this you can use the `-v` flag on the `docker run` command. This flag receives first, the volume name, and second, the path in the container to where the volume mapping is attached. The two parts must be separated by a `:`.

```
docker run -d -p 3000:80 --rm --name feedback-app -v feedback:/app/feedback feedback-node:volumus
```

Now if you stop and remove this container, you can see that `docker volumes ls` command will show you that the volume is still there. So if you run another container with the same name and conatiner path for the `-v` flag, you will see that you still have access to the data that was created during the time that the previous container was live.

## Bind mounts

Bind mountes can help us with a different problem. Remember if you change your source code while a container is running, those changes will not be reflected in your application unless you stop that container, rebuild your image and run another container on it. But during development this would be a pain in the ass! This is where bind mountes come to help.

Bind mounts have some similarities with volumes, but there is one key difference. Where volumes are managed with Docker and we don't really know where on our local machine they are, with bind mounts we do know where they are, because we, as developers, set the path to which the container's internal path should be mapped on our local machine. So you can put your source code into a bind mount, and make sure that the container is aware of that bind mount, and that the source code is not copied as a snapshot by the `COPY . .`, but instead from the bind mount. This way, the container will have always have access to the latest version of the source code.

So in conclusion, bind mounts are great for persistent, editable (by you) data; that is, the source code. Again compare it to volumes. Volumes are great for persistent data, but editing that data is not really possible.

But how can we add a bind mount? Again, since a bind mount is related to a container and not an image, it cannot be implemented in the Dockerfile. Instead, it should be implemented in the terminal for the `docker run` command. To do this, you would have to insert another `-v` flag to the command. This one, receives first, the absolute path to the directory of source code, then a `:`, and finally, the path in the container to which you want to map your local source code directory. So this would be the command:

```
docker run -d -p 3000:80 --rm --name feedback-app -v feedback:/app/feedback -v "C:\Users\omida\Desktop\docker-practice
\047-data-volumes-01-starting-setup\data-volumes-01-starting-setup:/app" feedback-node:volumus
```

> Note that there are two `-v` flags. The first one is a named volume to persist user input data. The second one is a bind mount to track source code changes.

> If the absolute path to the local source code directory has some special characters or some white spaces, you might want to wrap the whole bind mount flag value inside `" "`.

> There is one important thing to remember: You should make sure Docker has access to the directory which you are sharing as a bind mount. You can do this by accessing the `Settings` of Docker, and going under `Resources` section. (You probably don't need to do anything if you are on windows.)

Now if you run this command, you see that the container will not start. Actually, the container seems to start and shut down immediately afterwards. You can re-run the container without the `--rm` flag in order to preserve it even if it shuts down. Then inspect the container's logs using the `docker logs feedback-app`.

You will see that Docker has failed because it could not find the `express` module. What is wrong? This has something to do with the bind mount.

Remember what we did with the bind mount command? We copied everything inside the project root directory to the `/app` directory inside the container. We are actually replacing everything inside `/app` of the container with everything inside the project's root directory. So this command is actually overwriting three layers of Dockerfile commands:

```Dockerfile
COPY package.json .
RUN npm install
COPY . .
```

We are actually getting rid of the `node_modules` folder in the container's `/app` directory. We don't have the `node_modules` folder in our local directory either. So the `/app` directory inside the container will lose it also, and it would have none of the dependencies the applciation needs. How should you fix it?

We can tell Docker that there are certain parts inside the container's file system that should not be overwritten from outside - in case we have such a clash. This is done by an **anonymous volume**. This is done by adding yet another `-v` flag to the `docker run` command. Look at the final `-v` flag:

```
docker run -d -p 3000:80 --rm --name feedback-app -v feedback:/app/feedback -v "C:\Users\omida\Desktop\docker-practice\047 data-volumes-01-starting-setup\data-volumes-01-starting-setup:/app" -v /app/node_modules feedback-node:volumus
```

> Note that with bind mount in place, you actually don't need to include the `COPY . .` command layer inside the Dockerfile. However, we only use the bind mound in the terminal command when we are developing the project. Remember that we use bind mount to reflect source code changes in the running container. In production, there would be no code changes, so you would not need a bind mount. In production you always want a snapshot of your code in the running container.

> You don't actually need to `COPY` everything (`.`) from your local project directory into the image. You can safely ignore some files by listing them inside a `.dockerignore` file that you can create inside the root directory of your project. For instance, you almost always want to ignore the `node_modules` folder if you have executed `npm install` on your local project.

```
<!-- .dockerignore -->
node_modules
```

## Arguments and Environment variables

Docker supports **build-time** arguments (ARG) and runtime environment variables (ENV).

Arguments allow you to set flexible bits of data (variables) in your Dockerfile which you can use to plug different values into certain Dockerfile instructions based on arguments that are provided with the `--build-arg` flag.

Environment variables are available inside a Dockerfile and also in application code. You can set them with the `ENV` command inside a Dockerfile, and then provide concrete values for that environment variable with the `--env` option on `docker run` command.

Environment variables and arguments allow you to build more flexible images and containers, because you won't have to hardcode everything into them. Instead, you can set them **dynamically** when you build an image or run a container.

As an example, in the source code of the `server.js` file of the sample project, you see this code:

```js
app.listen(80);
```

The port on which a webserver listens for requests can be set via an environment variable. You can replace the hardcoded `80` with an environment variable in your code using `process.env.PORT`, and then set it using Docker. So you can update the code above as:

```js
app.listen(process.env.PORT);
```

Now to set the `PORT` environment variable with Docker, you can announce it in the Dockerfile.

```Dockerfile
# other command layers
COPY . .
ENV PORT 80
EXPOSE $PORT
```

You can now rebuild your image:

```
docker build -t feedback-node:env .
```

And then run a container again:

```
docker run -d --rm -p 3000:80 --name feedback-app -v feedback:/app/feedback -v "..." -v /app/node_modules -v /app/temp feedback-node:env
```

But you are not limited to the value you have set for `ENV PORT` in the Dockerfile. You can stop this container, and set another value (for example, `8000`) for it when you are running another container using the `--env` flag on `docker run` command.

```
docker run -d --rm -p 3000:8000 --env PORT=8000 --name feedback-app -v feedback:/app/feedback -v "..." -v /app/node_modules -v /app/temp feedback-node:env
```

And note that you don't need to rebuild your image since you didn't change your Dockerfile. You set the environment variable in the terminal run command.

> You can also use `-e` instead of `--env`. You can also use multiple `-e` or `--env` flags if you need to set multiple environment variables. You can also set your environment variables in an `.env` file located at the root directory of your project, and then refer to the file using the `--env-file` flag on the `docker run` command. This is probably the best way to go.

```
docker run -d --rm -p 3000:8000 --env-file ./.env --name feedback-app -v feedback:/app/feedback -v "..." -v /app/node_modules -v /app/temp feedback-node:env
```

Now let's see how we can use arguments in connection with environment variables. You set the `ENV PORT` to `80` in the Dockerfile. It is a hardcoded default value. You can still make `80` be dynamically accepted by Docker using arguments.

```Dockerfile
# other commands
ARG DEFAULT_PORT=80
ENV PORT $DEFAULT_PORT
EXPOSE $PORT
# other commands
```

You can now build more than one instances for your image, each for a different mode; `web-app` and `dev`. The `DEFAULT_VALUE` provided to the Dockerfile can be used for the `web-app` image, and for the `dev` image you can set a different default value using the `--build-arg` flag on the `docker build` command.

```
docker build -t feedback-node:web-app .
docker build -t feedback-node:dev --build-arg DEFAULT_PORT=8000 .
```

So now you have two images based on the same Dockerfile. You can now be more flexible in creating images.

# Networking cross-container communication

Now that you know how you can persist data with containers, you need to learn about networks and how you can network multiple containers and make them communicate with each other. This section is mainly concerned with connecting containers to external networks, and also connecting containers together.

## Three types of container communication

### Container-www connection

Imagine you have a container with your application inside it, and this application needs to talk to an API at some URL like `some-api.com/` out in the WWW. So your application needs to be able to send requests to the API on the web.

### Container-localhost connection

Sending HTTP requests is not the only type of connection needed for a Dockerized app inside a conatiner. Your application might also need to communicate with some other service on your local machine which might not be Dockerized.

Take the example project of this section as example. This project is a web application running on our local machine, connecting to a database that is also running on our local machine. It also connects to an API on the web, but we don't need to wory about that since it already works fine and we don't need to do anything about it.

At this stage, we want to Dockerizing our web server application. So our web application will run inside a container, but the database would still be live on our local machine and not inside a container. In other words, the database will not be Dockerized in this example. We will take care of that in the next part. We just want to establish a connection between a Dockerized web application and a non-Dockerized database running on the local machine.

Let's build an image based on the Dockerfile existing inside the project files:

```Dockerfile
FROM node
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
CMD ["node", "app.js"]
```

Using this terminal command:

```
docker build -t favorites-node
```

> We didn't provide a tag for the image name, so we are actually using `latest` as default tag.

Then run a container on this image:

```
docker run --name favorites --rm -p 3000:3000 favorites-node
```

Your container will start and crash immediately. You can see the error since we did not use the `-d` flag on the `docker run` command. It is due to database connection failure. So the application inside the container could not connect to our database running on our local machine. You can inspect the server code and you see that we are trying to connect the server to database using connection URL `mongodb://localhost:27017/swfavorites`. This connection was not successful and therefore the the `app.listen(3000)` code did not execute, which in turn, caused the container to crash. How can we establish this connection?

It turnes out that for this type of communication, Docker is capable of parsing and understanding `host.docker.internal` string in the connection URL used to connect to a locally running database. Go ahead and replace `localhost` with this domain, and it will be translated to `localhost` by Docker: `mongodb://host.docker.internal:27017/swfavorites`

```js
mongoose.connect(
  "mongodb://host.docker.internal:27017/swfavorites",
  { useNewUrlParser: true },
  (err) => {
    if (err) {
      console.log(err);
    } else {
      app.listen(3000);
    }
  },
);
```

Obviously, for this to work, you need to have the MongoDB server installed and running on your machine. The other better way to make this whole application work, is to have the MongoDB server run inside another container. This way, you would have to establish connection between two containers; one container for your web application, and one for your database instance. This leads us to the 3rd type of communitaion, which is container-container connection.

### Container-container connection

Your application in a container might need to communicate with another application in another container. For example, your web server application might want to talk to a database instance running in another container. Building applications with multiple containers is quite a common scenario. This will free you from having to install the database server manually on your local machine. Docker container of the database will take care of that.

> With Docker containers it is strongly recommended that each container be responsible for only one thing. So your server application must run in one container, and your database in another.

So now, for the first time, we are going to create and run 2 containers at the same time, and these two containers should be able to communicate with each other.

To run a container for MongoDB, you don't need to write a Dockerfile and create an image based on it. The MongoDB image file is available on Docker hub, ready to be downloaded and used. That is an official MongoDB image. So let's run a container based on this official image:

```
docker run -d --name mongodb mongo
```

You can observe the running container using the `docker ps` command. You now need to alter the web application code to be able to connect to this database container. This is the tricky part. Referring back to the previous section, `host.docker.internal` no longer works in this scenario. You can use the `docker container inspect` command to inspect the database container we just executed:

```
docker container inspect mongodb
```

In the information returned by this command, you should be able to find an `IPAddress`under`NetworkSettings` property. It is something like `172.17.0.2`. This is the IP address of the database container. You can use it to connect to this container. Go ahead and replace `host.docker.internal` string with this IP address in the database connection URL in the server code.

```js
mongoose.connect(
  "mongodb://172.17.0.2:27017/swfavorites",
  { useNewUrlParser: true },
  (err) => {
    if (err) {
      console.log(err);
    } else {
      app.listen(3000);
    }
  },
);
```

You can now rebuild the web server application image, since you just altered its source code, and then run a container on it.

```
docker build -t favorites-node .
docker run --name favorites -d --rm -p 3000:3000 favorites-node
```

You should now be able to observer two containers running on your machine that are actively communicating with each other. However, it was not quite a convenient process to go through, since we had to inspect into the database container to find the IP address, and then replace it in the connection URL, and in turn, rebuild your server application image frequently. There should be a more elegant way of doing this. It turnes out there is: **Docker networks**.

#### Docker networks

With Docker, you can create networks. When you have multiple containers, you can put all these containers in a network by inserting `--network` option on the `docker run` command. This will automatically perform IP lookup and resolving process (we did it manually in the previous section) to create a network through which containers can connect to each other.

To implement this networking system of Docker, go ahead, stop and remove both conatiners first. Now let's start MongoDB image container with the `--network` flag. Now there is a twist here. Unlike volumes, that are automatically created when you use `-v` flag in the `docker run` command, you have to create networks manually before you run a networked container. So you first need to use `docker network create` command to create a network and assign a name to it.

```
docker network create <network-name>
docker network create favorites-net
```

You can also observe your networks using the `docker network ls` command. You will see some default networks created by Docker, which you can ignore.

You can then refer to your network in the `docker run` command.

```
docker run -d --name mongodb --network favorites-net mongo
```

Now your database container is running and connected to your network. Now if you run your server application container also connected to this network, how will these containers be able to talk to each other? We should somehow get rid of hardcoding `172.17.0.2` IP address of the database from the connection URL. Docker should automatically configure that for us. It turnes out this is pretty simple. If two containers are parts of the same network, you can simply refer a container by mentioning its name. So in the connection URL, you would just have to write the database container's name which is `mongodb` as you named it when running it.

```js
mongoose.connect(
  "mongodb://mongodb:27017/swfavorites",
  { useNewUrlParser: true },
  (err) => {
    if (err) {
      console.log(err);
    } else {
      app.listen(3000);
    }
  },
);
```

Docker will automatically translate `mongodb` to the database container's IP address.

> It is important to understand here that Docker will NOT alter your source code under the hood. It will not change `mongodb` in your connection URL. Instead, Docker owns the environment in which your application runs. So if an HTTP request leaves your application's continer, Docker detects it and then, it will parse and understand your URL.

You can now rebuild your server application image since you altered its code:

```
docker build -t favorites-node .
```

And then run a conatiner on it, this time putting this container in the `favorites-net` network too. Remember both containers should be parts of the same network.

```
docker run --name favorites --network favorites-net -d --rm -p 3000:3000 favorites-node
```

> In the `docker run` command for a container, you only need to expose connection ports if you need to connect to that container from your local machine. Note that we didn't need to expose a connection port for the the database container, since we didn't need to connect to this container from our local machine. The database containers was only meant to be accessed by our web application container and this connection is established via Docker network.

#### Final considerations

There are some matters for which you can optimize this network of containers a bit. For instance, you always lose
all the data stored in the database whenever you shut down its container. You can fix this with volumes. But we will deal with this and some other things when we are going to build a multi-container application in the next section.

# Building multi-container applications

We are now going to build a more realistic application. Most applications involve multi services running on separate containers: database, backend web server, frontend. You are now going to practice what you learned in the previous section. You are not going to learn anything new here.

The example project that we are going to work on in this section involves three parts:

1. Database: A MongoDB database that stores data generated by our application
2. Backend web app: A NodeJS REST API that exposes no GUI, but simply accepts and returns simple JSON data
3. Frontend app: A React SPA

This is pretty common pattern in designing different parts of a whole project. Our backend web app will comminucate with the database, and our frontend app will communicate with the backend web app. Here is the overall file structure of the application:

```
root:
+ backend
+ frontend
```

To run this whole application without any use of Docker, you would have to first, move into the `backend` directory and run `npm install`. Then you can run `node app.js` to run the backend application. In a second terminal, you can move into the `frontend` directory, and again run `npm install`. Then you can run the frontend app using `npm start` to (utilize a 3rd-party package under the hood and) run the app. Notice that these two processes are fully detached from each other and they are not connected by default.

You can now access the fronend app on `localhost:3000`. The backend app is running on `localhost:80`. You must also have MongoDB server installed and running on your machine for the whole packaged application to work. However, having to do this all manually is really frustrating. We can do this using Docker.

To Dockerize the whole application you will have three containers:

1. Database: Data should survive on container removal. Also, access to the database should be limited to specific users. The official Mongo database image that we are going to use gives us the option to add user access credentials.
2. Backend: Data should survive on container removal, not user input data that are going to be stored on database, but the logs that are generated by the backend application. These are stored in `access.log` file located inside `/logs` directory at the project root. This file should persist and should not be lost if the backend container is stopped and removed. In addition, for more convenient development process, source code changes should be immediately reflected in the running container.
3. Frontend: Again for more convenient development process, source code changes should be immediately reflected in the running container.

You don't need to learn anything new to implement all these requirements in Dockerizing this project, but it would be very challenging since there are a lot of requirements and syncing them together might be really hard.

## Dockerizing the database

Let's go for it. First, let's run a container for the database. We are going to use the official Mongo image according to all the requirements we mentioned. There is one important twist here. For this current stage, since the backend app is not yet Dockerized, it will still try to access the database on `mongodb://localhost:27017/course-goals` as indicated in the backend `app.js` file. To make this work, we would have to publish a `27017` port from the database container to the same port of our local machine. So we would have to use the `-p` flag in the `docker run` command for the database container.

> Remember that we can only do this if the Mongo official image does expose this port for us, and it turnes out it does. Refer to Mongo official page on Docker hub.

```
docker run --name mongodb --rm -d -p 27017:27017 mongo
```

If you now want to try the project to see if backend and database can communicate with each other, you should stop and restart the node server in its terminal.

> **Practical guide:** If you are going to use Postgres official Docker image, you must remember several important considerations. First, when initating the Postgres instance using a Docker container, you should expose Postgresql's default port 5432 to some port to your local machine, usually the same port (`-p 5432:5432`).

### Implementing additional requirements

> Based on the tutorial on which this note file is based upon, this section is added after basic implementation of all three containers of this application.

We are now going to implement data persistence and limited access. At the moment, If you stop and remove the database container, you will lose all its data. We need to make the data survive container removals. We can add a volume to the container running command using the `-v` flag, but since this is not our image (we have not created it), we don't know which path is used internally for storing data, but you can look at the Mongo official image page on Docker hub and find out about it. It is mentioned in the page that Mongo image is set up to store database data in `/data/db` path inside the container. So we are going to use a **named volume** on this path:

```
docker run --name mongodb -v data:/data/db --rm -d --network goals-net mongo
```

> Note that if the named volume `data` already exists for this container on the hosting machine, Docker will take that and load the data that exists in it up to the container. If it does not exist, Docker will create it.

> Remember that if your database is currenctly running, you cannot simply execute the command above, you would have to stop the container first.

Let's now go for database security issue around access limits. For this, according to the Mongo official page on Docker hub, the image supports two environment variables: `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD`. When running the database container with these environment variables, it will only grant access to the database with the set up credentials. To implement this, you would need to stop the container again, since we are going to re-run the container with some additional options regarding environment variables. Let's run it this way:

```
docker run --name mongodb -v data:/data/db --rm -d --network goals-net -e MONGO_INITDB_ROOT_USERNAME=max -e MONGO_INITDB_ROOT_PASSWORD=secret mongo
```

> The values provided for the environment variables are not safe. These are just for the sake of this example project.

Now when this container runs, you will see that your application will no longer be able to connect to the database. So you would have to update your backend code, where you are trying to connect to the database in `app.js` file. You should manipulate the URL connection string in a way that Docker is prepared to parse and understand. According to Mongo official page on Docker hub, you can do that like `username:password@` right before the database container name. Additionatlly, you would have to add `authSource=admin` at the end of the connection URL. So it would be like this:

```js
mongoose.connect(
  "mongodb://max:secret@mongodb:27017/course-goals?authSource=admin",
  {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  },
  (err) => {
    if (err) {
      console.error("FAILED TO CONNECT TO MONGODB");
      console.error(err);
    } else {
      console.log("CONNECTED TO MONGODB");
      app.listen(80);
    }
  },
);
```

You altered the backend code, so if you already have a backend image, you would have to rebuild it.

```
docker build -t goals-node .
```

And then run a container on it:

```
docker run --name goals-backend --rm -d -p 80:80 --network goals-net goals-node
```

Now your backend is successfully connected to the database container again.

## Dockerizing the backend app

To dockerize the backend app, you should first create a `Dockerfile` in the backend root. Let's now write the command layers:

```Dockerfile
FROM node:14-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 80
CMD ["node", "app.js"]
```

Before you go on and build your image file based on this Dockerfile, you must update your backend code to account for the Dockerized backend, because the backend code is still compliant with the non-Dockerized locally-running backend app. It still tries to connect to the database container throught `mongodb://localhost:27017/course-goals`. This needs to change. Currently, since we are exposing the `27017` port from the Mongo container to our local machine's `27017` port, the connection between the database and the backend app would be stablished based on a container-localhost connection type. So you are good to go with `host.docker.internal` in the database connection URL.

```js
mongoose.connect(
  "mongodb://host.docker.internal:27017/course-goals",
  {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  },
  (err) => {
    if (err) {
      console.error("FAILED TO CONNECT TO MONGODB");
      console.error(err);
    } else {
      console.log("CONNECTED TO MONGODB");
      app.listen(80);
    }
  },
);
```

Let's now build an image based on the backend Dockerfile:

```
docker build -t goals-node .
```

And now you can run a container on it. We need to consider the requirements.

```
docker run --name goals-backend --rm goals-node
```

Everything works fine and database connection is successfully established. But now we have another problem. The frontend app cannot connect to the backend container, since we did not expose any port from the backend container. So let's stop the current backend container.

```
docker run --name goals-backend --rm -d -p 80:80 goals-node
```

Now the frontend non-Dockerized locally-running app can connect to the backrnd app on port `80`.

> **Practical guide:** If you want to run your backend service in a container and make it connect to another container (e.g. [Postgres container](#dockerizing-the-database)), using `host.docker.internal` in your backend code will not work if your working on a Linux machine. In this case, you should use Docker bridge network gateway IP address which is usually `172.17.0.1`.

### Implementing additional requirements

> Based on the tutorial on which this note file is based upon, this section is added after basic implementation of all three containers of this application.

For the backend container, we also need data to persist. The data in this case would be the log files generated by the backend application. Also, we need changes to the source code be reflected live in the running container. So we need to add some volumes to the backend container too.

We need one volume for the log files. For this, you could either go for a named volume, not knowing where they are stored on the hosting machine, but to ensure they survive container removal, or you could go for a bind mount so you also read log files from the hosting machine. Let's now go for a named volume. Looking at the web application code, you can see that the logs are stored in the `/logs` folder at the project root. But you also know that the `WORKDIR` of the container is `/app`, so log files will be stored at `/app/logs` directory inside the container:

```
docker run --name goals-backend -v logs:/app/logs --rm -p 80:80 --network goals-net goals-node
```

Let's also implement a bind mount for live source code updates to the running container. Keep in mind that you also need to account for the container files that shoule never be overwritten by the hosting machine files.

```
docker run --name goals-backend -v "C:\Users\omida\Desktop\docker-practice\085 multi-01-starting-setup\multi-01-starting-setup\backend:/app" -v /app/node_modules -v logs:/app/logs --rm -d -p 80:80 --network goals-net goals-node
```

However, running the container like this won't do much about live code updates to the container. At the end of the Dockerfile, we are running the `app.js` file using `node`. This locks the code at the point of running the app. Node loads all the code in, and runs the application. To fix this, we need to add another dependcy to the backend application. So go ahead and remove `package-lock.json` from your local project. Then add a `devDependencies` to the `package.json` file of your project, and add `nodemon` package. This package will watch your project files and restart the Node server once it detects a change.

```json
{
  "devDependencies": {
    "nodemon": "^2.0.4"
  }
}
```

You would also have to add the proper script for this package to run:

```json
{
  "sripts": {
    "start": "nodemon app.js"
  }
}
```

Let's now update the Docker file `CMD` command layer:

```Dockerfile
CMD ["npm", "start"]
```

Now, as you have changed you backend source code, you need to rebuild your backend image:

```
docker build -t goals-node .
```

And then run a conatiner on it with the previous configuration:

```
docker run --name goals-backend -v "C:\Users\omida\Desktop\docker-practice\085 multi-01-starting-setup\multi-01-starting-setup\backend:/app" -v /app/node_modules -v logs:/app/logs --rm -d -p 80:80 --network goals-net goals-node
```

You can now check the running container's logs using:

```
docker logs goals-backend
```

And this will show you that Nodemon is taking over, running the backend application code and watching for its changes.

Let's now tweak some database-related stuff in the backend code. Currently, with the setup implemented for the database container, whenever you run the database container with a different environment variable values for username and password, your backend app will not be able to connect to the database since the username (`max`) and password (`secret`) are hardcoded into the database connection URL:

```js
mongoose.connect(
  "mongodb://max:secret@mongodb:27017/course-goals?authSource=admin",
  {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  },
  (err) => {
    if (err) {
      console.error("FAILED TO CONNECT TO MONGODB");
      console.error(err);
    } else {
      console.log("CONNECTED TO MONGODB");
      app.listen(80);
    }
  },
);
```

But you can use environment variables for that to inject dynamic values into the connection URL. To do this, you can add environment variables to the Dockerfile. You can also provide some default values for them using the `=` sign.

```Dockerfile
EXPOSE 80
ENV MONGODB_USERNAME=root
ENV MONGODB_PASSWORD=secret
CMD ["npm", "start"]
```

These environment variables will now be accessible in the container's environment and also in the running code. So you can use them in `app.js`.

```js
mongoose.connect(
  `mongodb://${process.env.MONGODB_USERNAME}:${process.env.MONGODB_PASSWORD}@mongodb:27017/course-goals?authSource=admin`,
  {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  },
  (err) => {
    if (err) {
      console.error("FAILED TO CONNECT TO MONGODB");
      console.error(err);
    } else {
      console.log("CONNECTED TO MONGODB");
      app.listen(80);
    }
  },
);
```

Let's now stop the backend container and rebuild your backend image, then run the container on it with the environment variables set.

```
docker build -t goals-node .
```

Then run the container with the environment variables, or leave them to their defaults:

```
docker run --name goals-backend -v "C:\Users\omida\Desktop\docker-practice\085 multi-01-starting-setup\multi-01-starting-setup\backend:/app" -v /app/node_modules -v logs:/app/logs -e MONGODB_USERNAME=max --rm -d -p 80:80 --network goals-net goals-node
```

Your backend container will effectively connect to the database container.

> You can also add a `.dockerignore` file to the project's root so that you could make the `COPY` command layer in the Dockerfile to ignore some files from being copied to the container.

```
node_modules
Dockerfile
.git
```

## Dockerizing the frontend

Create a Dockerfile first in the project root. Let's now write command layers:

```Dockerfile
FROM node:14-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

> The last command `CMD` runs a script attached to a 3rd-party library that was installed by the `RUN npm install` command.

You can now build your image:

```
docker build -t goals-react .
```

Then run a container on this image:

```
docker run --name goals-frontend --rm -d -p 3000:3000 goals-react
```

A container runs, but once you try to access it inyour browser on `localhost:3000`, it will crash and be removed. You can re-run the container without the `-d` flag to see its output logs. As it is said in the logs, the development server runs, but the container crashes right after it with no other log. This problem is specific to the React project setup.

You need to run the frontend container with the `-it` flag. This means that the container will become interactive, although you are not really going to interact with it. However, a React project needs this _Input Trigger_ to keep the frontend server live.

Up until this point, this whole application is Dockerized and all three containers are actively communicating with each other. Let's now add some other parts of our initial requirements, like persisting data. Additionally, these three containers are connecting together through your local machine. It would be much better if you could put all these containers in one Docker network, so they would be able to connect together just with their container names. Let's first stop all three containers to address these issues.

> **Practical guide:** If you are using `serve` Node package to publish a built version of your React application, you should remember that this package exposes port `3000` to your local machine. Therefore, if you are going to run a Docker conainer for your frontend React application you would have to connect `3000` to a port on your local machine (`-p <some-port>:3000`)

### Implementing additional requirements

Let's also implement live source code updates to the container for the frontend container. For this, you first need to stop the frontend container. Let's then restart this container with a bind mount so changes to the code would be immediately reflected in the container.

Note that all the frontend source code is located inside the `src` folder, so you don't need to mount the whole root directory of the container to your local root directory of the project. Instead, you can simply connect the two `src` folders in your local project and the container. So you would also need the absolute path to the `src` folder in your local project.

```
docker run -v "C:\Users\omida\Desktop\docker-practice\085 multi-01-starting-setup\multi-01-starting-setup\frontend\src":/app/src --name goals-frontend --rm -p 3000:3000 -it goals-react
```

Remember that in this case, you don't need Nodemon to set up a serving mechanism that watches for file changes, because the React project, by default, is configured to react to file changes.

> Windows uses might confront with an error on application reloading upon code changes. This happens if you are using WSL2 for Docker. You can learn how to use the Linux file system instead on your windows machine instead of the regular windows file system. If you do this and create your project in the Linux file system, this error will be fixed. This information is available on _Access Linux filesystems in Windows and WSL 2_ on `devblogs.microsoft.com`.

There is a final consideration about the image building process. It takes quite long for the frontend application to build its image. It is partly because there are more dependencies here, and `npm install` takes longer. Another reason is the order of command layers in the frontend Dockerfile:

```Dockerfile
RUN npm install
COPY . .
```

This means that after the `node_modules` folder is downloaded to the project directory, we copy everything, including the `node_modules` to the container filesystem, and that takes a long time. The solution to this is again, a `.dockerignore` file.

```
node_modules
.git
Dockerfile
```

With this ignore file in place, the image building process should be much faster now.

```
docker build -t goals-react
```

And you can run a container on it.

> If you want to Dockerize a frontend React application build using Vite, you will most probably need to implement the Dockerfile like this:

```Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package.json .

RUN npm install

RUN npm i -g serve

COPY . .

RUN npm run build

EXPOSE 3000

CMD [ "serve", "-s", "dist" ]
```

## Adding Docker network

Let's first list all the currently available network.

```
docker network ls
```

You can create a network and name it `goals-net` using this command:

```
docker network create goals-net
```

With this network, you can run all three containers again, this time putting them all in this network. Let's start with the database container.

For the database container, we no longer need to publish an access port. Containers in the same network can easily communicate with each other. So you would only need to add the container to the network by adding `--network` flag with the network name `goals-net`.

```
docker run --name mongodb --rm -d --network goals-net mongo
```

Let's continue with the backend container. For the backend, we also need to alter the source code to account for container networking.

```
docker run --name goals-backend --rm -d --network goals-net goals-node
```

Now inside the source code, you would have to update the database connection URL, since it is currently trying to connect to the database using your local hosting machine on `host.docker.internal` string. This has to change to the database container name `mongodb`.

```js
mongoose.connect(
  "mongodb://mongodb:27017/course-goals",
  {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  },
  (err) => {
    if (err) {
      console.error("FAILED TO CONNECT TO MONGODB");
      console.error(err);
    } else {
      console.log("CONNECTED TO MONGODB");
      app.listen(80);
    }
  },
);
```

You altered your backend source code, so now you have to rebuild your backend image.

```
docker build -t goals-node .
```

Let's now run the backend conatiner while attaching it to the same network and removing its published port.

```
docker run --name goals-backend --rm -d --network goals-net goals-node
```

Let's now go for the frontend container. In this case alse, you need to alter the source code first. So in `App.js` file inside the `frontend` directory, you would have to replace all instances of `localhost` string with the backend container name `goals-backend`.

```js
const response = await fetch("http://localhost/goals");
// change to:
const response = await fetch("http://goals-backend/goals");
```

Then rebuild your frontend image:

```
docker build -t goals-react .
```

Then run a container on it while adding it to the network `goals-net`. Keep in mind that you still need to expose `3000` port number since you need to access this container from your local machine.

```
docker run --name goals-frontend --network goals-net --rm -p 3000:3000 goals-react
```

However, you will now receive `ERR_NAME_NOT_RESOLVE` error. It is important to understand that all the React code (which is eventually compiled into simple JavaScript code) is executing in the browser. The browser is not inside the frontend container. So the frontend source code, in which we altered `localhost`s to `goals-backend`, will eventually end up in the browser, because the `CMD` command layer in the frontend Dockerfile uses a 3rd-party package to just serve the code to the browser. When this code goes into the browser, it won't have any idea about the backend container name. The only thing running in the frontend container is the 3rd-party development server, serving the application to the browser. This is different from the backend code. The backend Dockerfile's `CMD` layer uses node itself and runs the code inside the container. So we had no problem there.

How can you fix this? So replacing `localhost`s with backend conatiner name is doing any good. You should go back to `localhost` in the React code, since this is what browsers can understand. With this revert, we also need to make sure that `/gols/` endpoint is accessible on `locahost` as it is needed in these code lines:

```js
const response = await fetch("http://localhost/goals");
```

This means that we still need to expose port `80` on the backend container, so that it would be available on `localhost`. This is all because a frontend project is meant to run some code in the browser.

Now that you have, again, changed your frontend source code, you have to rebuild its image:

```
docker build -t goals-react .
```

Then run a container on it without having to add this frontend container to the `goals-net` network.

```
docker run --name goals-frontend --rm -p 3000:3000 -it goals-react
```

Now let's go back to the backend conatiner. First stop the running backend container. Then re-run it while exposing port `80`.

```
docker run --name goals-backend --rm -d -p 80:80 --network goals-net goals-node
```

Now all your containers should be up and running, and they are fully able to connect to each other.

Let's now add data persistance, access limit, live source code updates and other requirements.

## Some final considerations

1. We are currently using pretty long `docker run` commands. It is pretty easy to make mistakes in writing these commands. It would be great if we would not have to remember them all. This is what the next section is about.
2. The container setups that we went through were **development-only setups**. This is not optimized for production. We have to do other things in order to be able to put these containers into a production server.

# Docker compose: multi-container orchestration

We are now going to Dockerize an application with 3 parts (database, backend, frontend) using **Docker compose**. Docker compose helps you with automating multi-container setups.

## What is Docker compose?

Docker compose is a tool that allows you to replace multiple `docker build` and `docker run` commands with just one configuration file, including a set of orchestration commands to start all those containers at once, and you can also use one command to stop everything. With Docker compose, there would be just one command.

Let's also understand what Docker compose is NOT. Docker compost will not replace Dockerfiles for custom images. Docker compose and Dockerfiles work together. Docker componse also does not replace images or containers. It just makes working with them easier. Docker compose is not suited for managing multiple containers on different hosts (machines).

Docker compose can be used for development and for production as you will learn througout this section. But let's now have an overview of how to work with Docker compose.

You start by writing a Docker compose file. Docker compose is not primarily about executing commands in the terminal. Instead, you will put a lot of configuration into the Docker compose file. The hardest and most important things you must define in a Docker compose file, are the so-called services, which are somewhat the same as containers. Below every service, you can configure that service. Again, service here means a container.

In a Docker compose file you can do:

1. Define which ports should be published
2. Which environment variables a service might need
3. Define volumes for containers
4. Assign networks
5. And basically everything you can do with Docker commands in the terminal.

The main idea behind Docker compose is to replace running Docker commands in the terminal.

## Creating a Docker compose file

To create a compose file, you need to create a `docker-compose.yaml` file in your project root, next to `frontend` and `backend` folders.

> A `.yaml` file format is a text format where you use indentation to express dependencies between configurations inserted into the file.

### `version`

In a Docker compose file you should describe your multi-container environment. You always start with defining a `version` key. With version, we don't mean a version of our app. It is the version of the Docker compose specification that we are going to use. The version you define here affects the features you can use in this compose file. This is due to the fact that Docker compose specifications and its syntax is under active development. You can visit `docs.docker.com/compose/compose-file/` to learn more about different available versions.

```yaml
version: "3.8"
```

### `services`

The next configuration to add is the `services` key. This key accepts nested values with indentations on the line after it. Yaml uses indentations to express dependencies. Everything indented by 2 blanks will be a child to the `services`. This key needs at least one child element. Now that you have 3 containers for your application, you will have 3 services here. You can choose names of your choice for these containers.

```yaml
version: "3.8"
services:
  mongodb:
  backend:
  frontend:
```

Now you can define configurations for each container. You should do that by another level of indentation.

### Configuring the database service

Let's take a look back at the commands we used previously in the terminal.

```
docker run --name mongodb -v data:/data/db --rm -d --network goals-net -e MONGO_INITDB_ROOT_USERNAME=max -e MONGO_INITDB_ROOT_PASSWORD=secret mongo
```

Let's now translate this into Docker compose. We first need to mention the image name that we are going to use. We are using the official Mongo image called `mongo`. It should be mentioned under the `image` key nested inside the `mongodb` service name. For this key, you can also put a URL to an image hosted somewhere else. You can also put the name of a custom image that you have created.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
  backend:
  frontend:
```

We also want this service to run in **detached** mode, and we also want it to be **removed** once it is shut down. Good news is that you don't need to specify these configurations, since your services are automatically removed once you shut them down. The detached mode can also be specified when you run all your services. So you don't need to mention any of these two configurations in the Docker compose file.

You need to add your volumes to the configuration list. This is done using the `volumes` key at the same indentation level as `images`. The `volumes` key receives volumes with another level of indentation. Remember the for each volume that you define, you need a `-` at the beginning of the indented line. For a **named volume**, you almost use the same syntax that you inserted in the terminal:

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
  backend:
  frontend:
```

> It is important to keep in mind that with named volumes, in addition to defining them inside a service, you should also define them in the outer most level, next to the `services` key. This key will accept nested volume names with a `:` at the end of each name. This syntax might seem a bit strange. Note that this is not needed for **anonymous volumes** and **bind mounts**.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
  frontend:

volumes:
  data:
```

> If you use the same volume name in different services, the volume will be shared between those services.

Let's now add environment variable configurations. It is done using the `environment` key, at the same indentation level of volumes. This key accepts nested entries, one indentation level deeper. Each environment variable entry can have one of the two formats: `name: value` or `- name=value`.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    environment:
      - MONGO_INITDB_ROOT_USERNAME=max
      - MONGO_INITDB_ROOT_PASSWORD=secret
  backend:
  frontend:

volumes:
  data:
```

> In a `.yaml` file, whenever you want to insert a single value, you need a `-`, while if you are going to insert a key-value pair, you don't need the `-` and instead of a `=`, you need a `:`.

For defining environment variables, you can also refer to an environment variable file. To do this, you can create an `env` folder in your project root, and in there, create a `mongo.env` file with its environment variables:

```env
MONGO_INITDB_ROOT_USERNAME=max
MONGO_INITDB_ROOT_PASSWORD=secret
```

And then refer to this file in the Docker compose file using the `env_file` key at the same level of volumes and image. This key accepts **relative paths** to a list of environment variable files.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
  frontend:

volumes:
  data:
```

> It is important to keep in mind that when you use Docker compose, you don't really need to define the **network** in which you would want your services to run. Docker compose will automatically create an environment or network where all your services will run in it. If your serivces are all mentioned in one Docker compose file, they will all be part of a network created by the Docker compose. This does not mean that you cannot define networks manually in a Docker compose file. You can do it using the `networks` key at the same level with `image`, `volumes`, `env_file` or `environment`.

### Configuring the backend service

Let's now write the Docker compose file for the backend service. On whic image should the backend service be based? Remember from the previous section that we built an image from the backend's Dockerfile and named the image `goals-node`. But Docker compose can also receive configurations on how to build the image on its own. You don't have to do it manually in the terminal. You can do this under the `backend` key in the `.yaml` file using the `build` key, one level nested inside.

The `build` key needs the path to the Dockerfile based on which it can build the image. You can use a relative path.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
    build: ./backend
  frontend:

volumes:
  data:
```

> Notice that this is the simplest form of using the `build` key. You can also consider it an object, containing multiple nested keys: `context` receives the relative path to the service's Dockerfile, and `dockerfile` key that receives the Dockerfile's name existing inside the `context` directory. This way of filling the `build` key is only necessary if you have named your Dockerfile anything other than `Dockerfile`.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
  frontend:

volumes:
  data:
```

> Notice that the `context` path provided for the `build` key should lead to a directory where not only the Dockerfile exists, but also where the Dockerfile can execute its `COPY . .` command layer in relation to that path.

> If your Dockerfile uses some `ARG` command layer, you should refer to them in oyur Docker compose file using the `args` key under `build`. The `args` key acts as an object that can recive multiple other keys which are the arguments that you are going to use in the process of building the image based on the Dockerfile.

Let's now implement the conatiner running commands in the Docker compose file for the backend. Since we previously exposed port `80` from the backend container, we need to do it here too. Exposing ports in the Docker compose file is done using the `ports` key under `backend`. The `ports` key acts as an object that receives multiple ports if needed, each in the form of `- "80:80"`.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
    build: ./backend
    ports:
      - "80:80"
  frontend:

volumes:
  data:
```

Remember that we also need to put this service into a network, but we don't need to do it manually since the Docker compose tool will automatically establish the required network for us. Also, you don't need to add any keys for the `--rm` terminal container running command since Docker compose will run containers in a way that they will automatically be removed once they are stopped.

But we need to define volumes for this service. You know how to add a named volume, and don't forget to add it to the `volumes` key at the end of the Docker compose file.

Also, notice that we need multiple volumes here. We need a bind mount. Remember from the previous section that with bind mounts a terminal command we would have to add the absolute of the project directory on the hosting machine to the directory inside the container which contains the application source code. However, with bind mounts in a Docker compose file we can use a relative path; relative to the Docker compose file leading to the directory where your source code is located. Notice that with bind mounts, we don't need to specify them in the `volumes` key at the end of the Docker compose file.

We also need an anonymous volume to protect the `node_modules` folder installed in the container from being overwritten by our local directory of the project, which is most probably not going to include this folder. With anonymous volumes, again, we use a relative path to the directory inside the container which we want to protect against being overwritten.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
    build: ./backend
    ports:
      - "80:80"
    volumes:
      - logs:/app/logs
      - ./backend:/app
      - /app/node_modules
  frontend:

volumes:
  data:
  logs:
```

We are now going to add the two environment variables for the backend service. You already know how to add them. So inside the `env` folder, you need to add another, you can call it `backend.env`, then set your environment variables in it:

```
MONGODB_USERNAME=max
MONGODB_PASSWORD=secret
```

Then in the Docker compose file you can add the `env_file` key under `backend` and then insert the relative path to the env file you just created:

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
    build: ./backend
    ports:
      - "80:80"
    volumes:
      - logs:/app/logs
      - ./backend:/app
      - /app/node_modules
    env_file:
      - ./env/backend.env
  frontend:

volumes:
  data:
  logs:
```

There is one more key you can use for this service in a Docker compose file. And remember, this is only available in a Docker compose file, not in a terminal command for running a container. This key is `depends_on`. Using this key, you can determine if this container should depend on another conatainer, meaining that it would only run if the container that it depends on, is successfully set up and running. For instance, in this case, we only want the backend service to run if only the database service is up. If not, we don't want the backend service to run, it won't do any good. This key acts as an object and receives a list of service names, starting with a `-` at the beginning of the line:

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
    build: ./backend
    ports:
      - "80:80"
    volumes:
      - logs:/app/logs
      - ./backend:/app
      - /app/node_modules
    env_file:
      - ./env/backend.env
    depends_on:
      - mongodb
  frontend:

volumes:
  data:
  logs:
```

> It is extremely important to notice here that the names you give to each service can be referred to inside the source codes of your application where they are needed. For instance, in the backend source code, with the current setup for the Docker compose file, the connection URL to the database is using the database service name `mongodb`, just like before when we didn't use Docker compose. So we are still using all the networking stuff. The only difference here is that we are not establishing the network manually, it is done by Docker compose:

```js
mongoose.connect(
  `mongodb://${process.env.MONGODB_USERNAME}:${process.env.MONGODB_PASSWORD}@mongodb:27017/course-goals?authSource=admin`,
  {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  },
  (err) => {
    if (err) {
      console.error("FAILED TO CONNECT TO MONGODB");
      console.error(err);
    } else {
      console.log("CONNECTED TO MONGODB!!");
      app.listen(80);
    }
  },
);
```

### Configuring the frontend service

Let's define the configurations for the frontend service. For this service, we want it to run in interactive mode. This is something we haven't done up until this point with Docker compose. Other than this, we are completely familiar with the other configurations we are going to implement for this service.

To implement the interactive mode on this service we are going to use two keys under `frontend`: `stdin_open` and `tty`. We set them both to `true`.

You can also add a `depends_on` key for this service to make it depend on the `backend` service.

```yaml
version: "3.8"
services:
  mongodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  backend:
    build: ./backend
    ports:
      - "80:80"
    volumes:
      - logs:/app/logs
      - ./backend:/app
      - /app/node_modules
    env_file:
      - ./env/backend.env
    depends_on:
      - mongodb
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend/src:/app/src
    stdin_open: true
    tty: true
    depends_on:
      - backend

volumes:
  data:
  logs:
```

You can now use the `docker-compose up` command:

```
docker-comspose up -d
```

> **Practical guide:** Docker command `docker-compose up` might not work as expected. Instead you would have to use `docker compose up` with any flags that you need. This is also true about `docker-compose down`. You may very probably need to change it to `docker compose down`.

Everything should work fine at this point with your applications triple services.

## Some final considerations

### The `--build` flag on Docker compose

If you add the `--build` flag to the `docker-compose up` command, you will force Docker compose to rebuild all the images. Otherwise, if Docker compose can locate any of the images already built on the hosting machine, it will use them and not rebuild them.

If you just want to build images defined in your Docker compose file (we are specifically referring to your custom images) without starting their containers you can use `docker-compose build` command in the terminal.

```
docker-compose build
```

When you run `docker-compose up` the build step is automatically included if the image is not already built.

### Container names by Docker compose

Once you `up` a Docker compose file, you will then be able to list the containers using `docker ps`. You will see that the created containers do not have the exact name that you defined for them in the Docker compose file. Instead, their names consists of three parts, separated with `_` in between. Technically, the names you mentioned in the Docker compose files are **service** names, not **container** names.

1. Project root folder name
2. Service name you defined in Docker compose file
3. A number, usually starting from 1 and incrementing up

For instance, in this example project, you see your services names as:

```
docker-complete_mongodb_1
docker-complete_backend_1
docker-complete_frontend_1
```

If you want the container names to be exactly set as you want them, you can use `container_name` key under each service.

```yaml
mongodb:
  image: "mongo"
  volumes:
    - data:/data/db
  env_file:
    - ./env/mongo.env
  container_name: mongodb
```

However, you may probably don't want to do thatu unless you have a specific need.

## Docker compose up and down

How can you start services with Docker compose? To do this, you need the terminal, navigated into the folder where the `docker-compose.yaml` exists, and then you need to run one command:

```
docker-compose up
```

This will, by default, start your services in attached mode. To run your services in detached mode you can use `-d` flag.

```
docker-compose up -d
```

Now to shut down your services, you can use:

```
docker-compose down
```

However, this command will not delete the volumes you introduced into any of your services. If you want the volumes to be removed after the services are shut down, you can use `-v` flag:

```
docker-compose down -v
```

## Fresh-clearing all Docker system

```
docker builder prune -af
docker system prune -af
```

## Opening a shell inside a container

```
docker compose exec <container-name> sh
```

You can then ping for a specific service to see if docker network is working fine.

```
ping <service-name>
nslookup <service-name>
```

## Ispect containers using a docker network

```
docker network inspect <network-name>
```

Then to disconnect a specific container from that network:

```
docker network disconnect gibidoo-backend_default <container_id>
```

## Inspecting volumes

```
docker volume inspect gibidoo-backend_gibidoo-dev-data
```

## Filtering containers using a given volume

```
docker ps -a --filter volume=<volume-name>
```

Then to remove a container you can:

```
docker rm -f <container-id>
```

## List containers of a given compose

```
docker compose -f docker-compose.dev.yaml ps -a
```

# Utility containers and executing commands in containers

Utility containers are containers that only have a certain environment in them, like a NodeJS environment. The idea here is that they don't start an application when you run them, but instead you run them in conjunction with some command specified by you to execute a certain task.

> Notice that "Utility conatiners" is not an official term used by Docker.

## Why use utility conatiners

As an example, let's take an empty directory where we want to start setting up a project. Let's say we want to create a Node application in here. Up to this point, we have always worked with applications that are finished being developed. This time we are going to start a project from scratch with the help of Docker. So we want to start writing a NodeJS project without having Node installed on our machine. So there should be way of using Docker for this.

What you do with regular development processes is to start a project using `npm init` in the directory where you want to place your project. This will eventually give you a `package.json` file in which some properties are defined for you. But the problem is that, if you don't want to have NodeJS installed on your machine, you won't be able to use `npm` commands in your terminal. Let's now use Docker for this purpose. This is exactly where utility containers can help us.

## Different ways of running commands in conatiners

You can run the Node conatiner in interactive and detached mode; So using both `-it` and `-d` flags on `docker run`.

```
docker run -it -d node
```

This will run a container on the Node official image in interactive but detached mode. So it is waiting for commands while the terminal session is not attached to the container.

Now to run some command inside the running container, you can use `docker exec` with some command specific to Node environment. Keep in mind that if your command is going to get you into an interactive session with the environment, you also need to use the `-it` flag on this command as well. Now to specify in which terminal you want your command to be executed, you must type the container's name after the `exec` word. For example, to run `npm init` inside the currently running Node container, you can do this:

```
docker exec -it vigorous_dewdney npm init
```

You will now be asked some questions which are coming from Node's `npm init` command, without having NodeJS installed on your machine.

Notice that when you ran the Node container, a default command of Node was executed for you. That command made your container enter the Node's REPL environment. You can overwrite the Node conatiner's default command. To do this, you can use normal `docker run` command followed by the Node command you want to be executed inside the container right after running.

```
docker run -it node npm init
```

You will now, again, be prompted some questions related to the `npm init` command coming from Node.

Now up until this point, this concept of utility containers has not been so useful. But that is going to change soon.

## Building a utility container

To create a utility container, you will need your own image, so you have to create a `Dockerfile` at the project root directory.

```Dockerfile
FROM node:14-alpine
WORKDIR /app
CMD ["npm", "init"]
```

The point is that we don't want to limit the image to only execute the `npm init` command. We want to make it flexible so that the user of this utility container can run any command against this image. So we are going to delete the `CMD` layer:

```Dockerfile
FROM node:14-alpine
WORKDIR /app
```

And then build the image:

```
docker build node-util .
```

Then run a container on it in interactive mode. Additionally, we want to mirror the `/app` working directory of the container to the local root directory of the project. This way, anything you create inside the container will be available on your local project too. So you will be able to create a project on your local machine with the help of a container. This is the whole idea behind utility containers. To implement this, we can use a bind mount.

```
docker run -it -v "C:\Users\omida\Desktop\docker-practice\util-cont-proj\Dockerfile:/app" node-util npm init
```

This will run the container and enter interactive mode, so that you can answer the questions of `npm init` command to initiate a project. Once you are done with the questions, you will see that a `package.json` file appears in your local root directory of the project. This file is actually mirrored from the `/app` directory of the project to your local directory.

This is good, but we actually don't want literally ANY command being executed against the container, we only want `npm` commands allowed on this container.

## Utilizing `ENTRYPOINT`

We are now going to restrict our utility container to only accept `npm` commands; For example, `npm init` or `npm install`. We can also implement this contstraint in a way that the user can enter `docker run -it -v ... install` command and the container will automatically prepend `npm` to the user's `install` command. To do this, we can add another instruction layer to the Dockerfile using `ENTRYPOINT`.

`ENTRYPOINT` is pretty similar to the `CMD` command, but there is a slight difference. When you have a `CMD` in your Dockerfile and then insert a command in `docker run`, this command will override the `CMD` command specified in the Dockerfile, if there is one. But with `ENTRYPOINT`, any command that you insert into the terminal command, will be appended to the commanded added to the `ENTRYPOINT` layer in the Dockerfile.

So you can specify `npm` in the `ENTRYPOINT` command layer of Dockerfile.

```Dockerfile
FROM node:14-alpine
WORKDIR /app
ENTRYPOINT ["npm"]
```

You can now append any npm command after the image name on the container that you want to run. Let's first rebuild the image since we have altered the Dockerfile.

```
docker build -t mynpm .
```

Then run the container with `init` command which would be converted to `npm init` automatically because of the `ENTRYPOINT` layer.

```
docker run -it -v "/home/omidarmat/Desktop/docker-practice/Dockerfile:/app" mynpm init
```

You will now be asked the npm questions, then you will have a `package.json` file mirrored to your local project folder.

This will shut down the container right after, and you would have to use the `docker run` command again to execute another command on the container, for example, `npm install` to install all the required dependencies:

```
docker run -it -v "/home/omidarmat/Desktop/docker-practice/Dockerfile:/app" mynpm install
```

You can also use this command to install specific Node packages of your choice, for instance, Express:

```
docker run -it -v "/home/omidarmat/Desktop/docker-practice/Dockerfile:/app" mynpm install express --save
```

You will eventually be provided with `node_modules` folder as a result of the installation process.

Notice that we are, again, using pretty long terminal commands, for which we learned a solution; Docker compose.

### Using Docker compose

You can use Docker compose even if you are only working with one single container. To do this, first create a `docker-compose.yaml` file in the local root directory of your project. Then define your services in it.

> Refere to [Docker compose](#docker-compose-multi-container-orchestration) to remind you of command descriptions.

```yaml
version: 3.8
services:
  npm:
    build: ./
    stdin_open: true
    tty: true
    volumes:
      - ./:/app
```

Now to build the image and run a conatiner on it, you might think that `docker-compose up` will simply work. It works of course, but with a strange behavior. This behavior is due to the presence of `ENTRYPOINT` of `npm` in the Dockerfile. So it seems that the container tries to execute `npm ` command. To make this work fine, you need to use another command for Docker compose, which is `run`.

As more detailed information, keep in mind that `docker-compose up` is meant to be used with application containers, which are containers that start and should keep running. Here, however, we are talking about a utility container. You need to use `run` with the specific service name you want to start, followed by the command you want to run. So it would be:

```
docker-compose run npm init
```

> Notice that the `npm` mentioned in the command above is the service name. It is not a part of `npm init` command. The `npm` in the `npm init` command is appended to your command from the `ENTRYPOINT` layer of the Dockerfile.

You will now, again, be prompted the project initialization questions. And right after, the container shuts down. You might now need to run the service again with the `install` command.

> Remember that `docker-compose up` command, starts your container in a way that it would be removed automatically when it is shut down using the `docker-compose down` command. However, with `docker-compose run` command, this is not the case. You would have to add `--rm` flag to the command if you want the conatiner to be automatically removed once it shuts down.

```
docker-compose run --rm npm init
```

# Deploying Docker containers

In this module you are going to learn how to move from **local development** to **production**. We will go oever deployment overview and the general process. We will also review the pain points of the process.

> We are focusing on web app deployment in this section.

## From development to production

Containers are independant, isolated packages full of application code and environment which we can ship anywhere where Docker can run. Since they are standardized, Docker can run them anywhere where Docker is installed. Therefore, Docker conatiners can help us with problems we might face when shipping applications.

Without Docker, we would most probably end up in different development and production environments. This means that code which works fine locally, might not work at all once it is deployed on to a remote host on a remote server.

With Docker containers we benefit from isolated, standalone environment both during development as well as in production. Docker provides us with reproducable environment, easy to share and use. Therefore, what works on your local machine in a container, will also work in production, when your project is deployed on to a remote server.

### Things to watch out for

1. During development we use bind mounts a lot, but in production, when your container is deployed to a remote server, we should not really use them. Why? later...
2. Your containerized apps might need different setups for development and for production, which might sound strange at first. Some applications, like React apps, need a build step where the code is converted and optimized. This build step happens after development and before the app is deployed. Even with this in mind, you will learn how to ensure that you ship containers with reproducable environments.
3. With bind mounts, we should not use them in production, but we do use them in development. We will still learn how this will not contradict the idea behind containers, and it won't lead to different containers in development and production.
4. With multi-container projects, you will learn to figure out if you need to split your containers across multiple remote hosting machines. While you might be able to test everything with Docker compose on your local machine, for deployment, you might consider splitting your containers across multiple hosting machines.
5. In some situations we might go for a solution where we have less control over the deployment platform (on a remote host) and therefore, have less responsibility. That might be worth it as you will learn. It turns out that if you have to manage a remote host on your own, it brings a lot of responsibility. This lets us developers have easier time.

## Deployment process and providers

There are different kinds of projects you could be working on which utilize Docker. You might have one or more containers, deployed on one or more remote servers. We are going to look at each and every scenario.

We are going to start with a very simple NodeJS application with no database. It is just one image and one application in it. For this basic example, we are going to start with one basic possible deployment approach. In this approach:

1. where we set up a remote server
2. Then install Docker on that remote host (connecting via SSH for instance)
3. Then push our Docker image from our local machine where we developed the application to a Docker registry like Docker hub.
4. Pull that image from the remote repository to the remote hosting machine.
5. Run a container on the remote hosting machine and expose all ports to WWW, so end users can visit the application.

So in order to get started, we are going to need a remote server, a remote hosting machine. There are multiple hosting providers out in the world. Among them, there are free major hosting providers:

1. AWS: Amazon Web services
2. Microsoft Azure
3. Google Cloud

These are more than just hosting providers. These are cloud service providers which can help you with anything that you might want to do in the cloud, from web development, hosting, all the way up to machine learning and other stuff.

In this course we are going to learn different ways of bringin our Docker containers to life on AWS.

## Example: Deploy to AWS EC2 (DIY approach)

EC2 is a service that allows you to spin up your own remote hosting machine; your own computer in the cloud. You can then connect to these computers to then install any software on them, in our case Docker.

Three main steps to bring our Dockerized app on an EC2 instance:

1. Create and launch EC2 **instance**. Also create a **VPC** (Virtual Public Cloud). Also create a **security group** to control who has access to this instance.
2. Configure the security group to expose all required ports to the WWW, so that we can have incoming traffic to the EC2 instance.
3. Connect to the EC2 instance via SSH (Secure Shell) allowing us to run commands on that remote computer, and we will run a command to install Docker, and then another command to pull and run our container.

As for the example project in this section, let's first create the application image based on its Dockerfile.

```
docker build -t node-dep-example .
```

Then run a container on this image:

```
docker run -d --rm --name node-dep -p 80:80 node-dep-example
```

### Bind mounts in production

We didn't use a bind mount on the container we started in this example. There is a reason for this. There is a difference between when we run a container in development mode and in production mode. In development, while working on the app, our container should encapsulate the runtime environment, but not necessarily the code. The code during development should be instantly reflected inside the container. However, in production, where users are going to use our application, the container should really work standalone. You should **NOT** have source code on your remote machine. This is why when you build your image for production, you use `COPY . .` in the Dockerfile, in order to capture a snapshot of your source code and put it in the container.

> We don't define the bind mount in the Dockerfile since we want the image creation process to be flexible for different environments. With the `COPY` layer inside the Dockerfile, we can also add a bind mount to the `docker run` terminal command when working on our local project development. However, in production, we don't want the bind mount, so we can simply let the Dockerfile copy a snapshot of our source code into the image.
>
> Remember that we can have bind mounts defined in a Docker compose file. We will talk about treating Docker compose files in production later...

### Introducing AWS and EC2

You would probably want to rebuild your image based on your latest code changes. Then you run a container based on this image, this time, not on your local machine, but on a remote hosting machine.

To do this, go to AWS, sign up or sign in, and in the _AWS Management Console_, under _AWS services_, look for `EC2`, which allows you to create virtual servers in the cloud. You would then be redirected toward the ES2 dashboard. You can then find and clik on `Launch a new instance`. This will then start a wizard.

#### Connecting to an EC2 instance

##### Select an AMI

At the first page of the wizard, you can select an Amazon Machine Image (AMI). You can choose _Amazon Linux 2 AMI_ for `64-bit (x86)` system.

##### Select an instance type

You can choose a **Free tier eligible** instance. You can choose `t2.micro`.

##### Configure instance Details

For **Network**, make sure you have the default `vpc-37385...` option selected. You can leave all the other default settings as they are.

##### Review instance launch

At this stage you can review all your settings, and then click on `Launch`. You will instantly be prompted a modal window asking you to **Select an existing key pair or create a new key pair**. This key pair would be given to you eventually as a file, with which you can connect to this remote instance via SSH and to run commands on it.

Go on and create a new key pair, and name it whatever you want. You can then `Download Key Pair`. If you lose this key pair, you would have shut down your instance and start a new one. The key pair file that you will dowload will be of `.pem` format.

> You should not share your key pair with anyone.

You can now click on `Launch instances`. You will then be presented with a page containing a report on the _Launch status_. You can click on `View instances` to visit a table which lists all your running instances.

In the next step, we are going to try to connect to our running instance using SSH. SSH is a protocol for connecting from your local machine to a remote machine via the command line.

> On Linux and MacOS this is easily done since the regular terminal in these OSs is, out of the box, provided with the `ssh` command. On windows, you either need to set up **WSL 2**, or you can use a tool called **PuTTY**.

Now with everything set up, you can click on `Connect` in the list of running instances, and this will present you with another window providing information on how to connect to the running instance. You can choose **A standalone SSH client**. Here is the instruction list provided by AWS:

1. Open an SSH client.
2. Locate your private key file. The wizard automatically detects the key you used to launch the instance.
3. Your key must not be publicly viewable for SSH to work. Use this command if needed:

```
chmod 400 example-1.pem
```

4. Connect to your instance using the Public DNS:

```
ec2-18-218-126-91.us-east-2.compute.amazonaws.com

example:
ssh -i "example-1.pem" ec2-user@ec2-18-218-126-91.us-east-2.compute.amazonaws.com
```

Remember that connecting to your running instance is required in order to be able to install Docker and run conatiners on your remote instance.

> Keep in mind that you should still create and configure a security group. You can do it after starting your Docker container on the running instance. So we are keeping our focus on running a Docker container on the running instance.

In the bash terminal located at the root of your local project, where the `.pem` file exists, use this command to make sure that this key file has the right permissions to continue.

```
chmod 400 example-1.pem
```

Then use the example code provided by AWS in your bash terminal:

```
ssh -i "example-1.pem" ec2-user@ec2-18-218-126-91.us-east-2.compute.amazonaws.com
```

You will be prompted _Are you sure you want to continue connecting?_ where you can say `yes`.

Your terminal will now get connected to the running instance, and your terminal cursor will how that by a prefix of `[ec2-user@ip-172-31-45-61 ~]$`.

You can now install Docker here.

#### Installing Docker

To install Docker on the running instance, you can use this command:

```
sudo yum update -y
```

This will ensure all packages on the remote machine are updated and using their latest version. Then use:

```
sudo amazon-linux-extras install docker
```

> On the Amazon-based virtual instances, `amazon-linux-extras` command is available for you to install extra softwares like Docker.

After installation is done, you can use this command to run Docker on the running instance:

```
sudo service docker start
```

You can now use all Docker commands you learned, like `docker run` and everything else. This proves that now Docker is available on the running instance.

#### Pushing the local image to the cloud

You now need to push your local image to the remote machine. For this, you can select between two approaches:

1. Deploy your source code. In this approach, you copy everything in your project directory to the remote machine, and then you build your image there. This approach poses unnecessary complexity to the remote machine.
2. Build your image ahead of time. In this approach, you build your image on your local image and then deploy the built image on to the remote machine and then run a container on it. You can also build your image locally, push it to Docker hub, the pull it on the remote machine, and run it there.

We proceed with the 2nd approach. Make sure you are logged in to Docker hub:

- Create a new public repository and give it a name (e.g. `node-example-1`).
- Acquire the repository name and use it to push your image into it.

> Don't forget to open up a new local terminal. You cannot use the terminal connected to the remote running instance.

> You may want to add a `.dockerignore` file to your local project to prevent some files or folders, like `node_modules` or `Dockerfile`, from being included in the image. Don't forget to exclude `*.pem` files from your image.

```
sudo docker build -t node-dep-example-1 .
```

Now you have the image on your local machine. You can now push it to Docker hub by renaming it using the `docker tag` command.

```
sudo docker tag node-dep-example-1 omidarmat/node-example-1
```

This will now allow you to push this renamed image to Docker hub into your recently created repository.

```
sudo docker push omidarmat/node-example-1
```

> Remember that you have to be logged in to your Docker hub account via your local terminal in order to be able to use `docker push` command.

#### Running and publishing the app

Now with our image existing on the Docker hub repository, it is pretty easy to run it on the running instance. Let's proceed to the terminal that is connected to the remote instance.

```
sudo docker run -d --rm -p 80:80 omidarmat/node-example-1
```

You can then list your running containers on the remote instance using `docker ps`.

Your application container is actually running on the remote instance. Now the question is, how can we test it there? To do this, you can go back to AWS, on the page where you running instances are listed, and find the `IPv4 Public IP` column in the table, related to your currently running instance. This is the public IP address of your remote machine. You can optionally add a custom domain name on it. But for now we will keep using the IP.

So go to the browser and proceed to `18.218.126.91`. (This will be different for your instance) You will see nothing! This is because of a security feature. By default, your instance is disconnected from everything in WWW. No one is able to connect to this container except you with the SSH. This is where the **security group** comes to help.

To configure your security group, find and clik on the `security group` in your dashboard's left pane. You will most probably see a security group that is automatically created by EC2 launch wizard. It is currently attached to your instance. To prove this, you can go back to the running instances table, and inside the bottom sheet, you can find the `Security groups` key and observe its value.

This group controls which traffic is allowed on our EC2 instance. At the bottom of the `Security groups` page, you can find `Inbound rules` and `Outbound rules`. `Inbound` controls which traffics are allowed toward the instance, while `Outbound` controls which traffics are allowed to leave the instance to somewhere else.

You can see that, by default, every traffic is allowed in outbound. That is actually why the `docker run` command worked on your remote instance. So the terminal could reach out to Docker hub and download the image from there. For inbound rules, you see that only one port `22` of type `SSH` is open and allowed. So we now need to allow `HTTP` traffic to access this instance. Port `80` exposed by the terminal is the HTTP port. So currently, the application is connected to the running container inside the instance through port `80`, but the server instance itself is blocking all inbound traffic.

Go on and try to edit your inbound rules by adding a new rule to it. Select the type `HTTP`, which will automatically set the port to `80`, and make sure `Source` is set to `Anywhere`. Then click on `Save rule`. You have now created and configured the security group for your instance.

You can now try to access the IPv4 address of your instance in your browser, it works fine. Your application is officially up and running on the WWW.

#### Managing and updating the conatiner image

Imagine your app is online and running, and you need to update something in your code locally. Of course, this change would not be automatically reflected to the container image on the remote server. The process of updating the app on the remote server is easy though:

1. Build your image with the new updated code
2. Push your image to Docker hub
3. Make sure the updated image is used on the remote server

```
docker build -t node-dep-example-1 .
```

```
docker tag node-dep-example-1 omidarmat/node-example-1
docker push omidarmat/node-example-1
```

Now on a terminal connected to your remote EC2 instance, you need to find and stop the running container, which includes your previous version of code.

```
sudo docker ps
sudo docker stop <container-name>
```

But if you try to run a new container, it will first check if there is an image available on the server itself, and start a container on that. It won't go to Docker hub to get the new image. So to around this, you first need to manually pull the updated image from Docker hub into your remote server:

```
sudo docker pull omidarmat/node-example-1
```

Then run a new container on the updated image:

```
sudo docker run -d --rm -p 80:80 omidarmat/node-example-1
```

##### Terminating an instance

To terminate a running instance, you need to go to the instances table page, make sure your instance is selected, the under `Actions`, choose `Instance state` and then `Terminate`.

##### Disadvantages of DIY approach

The main thing to keep in mind in this approach is that you fully own the remote machine. You are fully responsible for it and for its security. You are also responsible for the configuration of the remote machine. You should also keep essentials software updated. You have to manage network and sercurity groups and firewalls. Therefore, if you don't know what you are doing here, you could easily set up an insecure EC2 instance that can be hacked or abused.

Additionally, SSHing into a machine is a bit annoying. Instead, you might very well prefer a deployment workflow where you don't need to do SSH things.

Of course, it is recommended to use easier approaches to deploy web applications. The DIY approach might not be suitable for complicated projects with multiple containers. It would require a whole different set of skills.

## From manual deployment (DIY) to managed services

Instead of running our own EC2 machines, you might very well want to use a managed service. This helps you avoid doing things that a developer natively is not trained for. The DIY approach is very nice if you are an experienced admin or cloud expert.

The managed and automated service on AWS is called **ECS**. ECS stands for Elastic Container Service. Other cloud providers also provides this service. The advantage of this kind of managed services is that the creation, management, updating is handled automatcally, monitoring and scaling is simplified, because AWS takes care of them all. Therefore, using a managed service is great if you simply want to deploy your application or containers. In this approach you have less control and therefore less responsibility.

However, using this kind of managed services means that you can't use Docker anymore. Instead, you will now use a service determined by the cloud provider and you would have to follow the rules of that service. Of course, while you cannot use Docker commands on this kind of services, you can still apply your knowledge about images and containers to the managed service that you are going to use. You will see that you are still able to work with images and containers, but now in conjunction with some other service.

## Example: Deploy to AWS ECS

Find ECS in AWS and click on it. ECS might not be covered to include a free tier plan. The page will walk you thorugh some steps to get started with Amazon ECS using a service called **Fargate**.

In this approach, we are still going to deploy the same image that we used in the previous approach. In the Amazon ECS introduction page, click on `Get started`. This will lead you toward a page where you find 4 steps of setting up Amazon ECS using Fargate.

Amazon ECS containes 4 objects related to each other:

1. Container definition
2. Task definition
3. Service
4. Cluster

### Container definition

At this stage, there are some example setups, but you need to click on `custom` with no preset image, memory and cpu. This will open a side drawer where you can define your custom container. It is important to understand that this drawer is asking you for fields that their values will otherwise be used as `docker run` flags like `-p`, `-v` and `--env`. Start filling in the required fields:

1. `Container name`: you can write any name, for instance `node-demo`.
2. `Image`: you need to write the image repository and name where your actual image is located. It can be `omidarmat/node-example-1`. If you are using some other registry service to host your image, you should write it's full URL address.
3. `Memory limits`: You can leave it as it is.
4. `Port mappings`: If you ran your container locally, you would use `-p 80:80` on the Docker command. You should do the same in this field. However, you don't need to specify 2 numbers for port mapping. The container's internal port will be automatically set to the same port number on the remote machine. So just put `80` here.
5. `Environment variables`: you can define your environment variables with `Key` and `Value` pairs.
6. `Network settings`: you are going to use this section when you need to deploy multiple containers.
7. `Storage and logging`: you can define bind mounts and volumes in this section.
8. `Log configuration`: you can configure an AWS logging service to persist your container logs so you can track them later.

You can finally click on `Update` and your container definition is complete.

#### Multiple container definition

### Task definition

A task is a blueprint for your application (according to AWS), and describes one or more containers through attributes. Some attributes are configured at the task level but the majority of attributes are configured per container.

Here you can tell AWS how it should launch your container; not how it should execute `docker run`, but how the server should be configured.

The task could be thought of as a remote server that runs one or more containers; a bit like EC2 instance, but managed and maintained by AWS. We just tell AWS how our containers should run and describe our environment. Here we are using `Fargate`. This is a specific way of launching containers, which launches containers in a **server-less mode**. So AWS does not really create an EC2 instance, but instead it stores your container, and whenever there is a request, it starts the container, handles the request, and shuts the container down again. This is a very cost-effective plan which will charge you the exact same amount as your container was overally up and running. You won't pay for the time duration when your container is idle and not running. You can then click `Next`.

### Service definition

A service allows you to run and maintain a specified number of simultaneous instances of a task definition in an ECS cluster. This, in the end, controls how the task shold be executed. It is here that you can add a `Load balancer` that manages all the heavy lifting of redirecting the incoming requests to the running containers.

You can click `Next`.

### Cluster configuration

It is the overall network in which our service will run. You can group multiple containers in one cluster, so that they will belong to each other logically, and that they can talk to each other.

Click on `Next`. And finally, after reviewing all your configuration, you can click on `Create`.

After the the creation process is done, you can click on `View service`. Here you can see all the information about your service. You can go to `Tasks` tab, and see the running task. Here you can find a `Public IP`. You can either type this IP directly into your browser, or map your domain name to this IP. You will see your application is live and running.

# Getting started with Kubernetes

In this and next sections we are digging deeper into a very specific way of deploying Docker containers. It is mainly about Docker and Kubernetes. Kubernetes is not a separate tool, but it is actually a framework, or a standard, which helps us with container orchestration in large scale deployments independant of the cloud provider you might be using.

In this specific section, you will be learning about some challenges in deploying containers, and then learnwhat is Kubernetes and how it is going to help you with these challenges. You will also learn about Kubernetes concepts and components. You will finally learn how you can use Kubernetes to put containers in production on a real cloud provider.

## Problems with manual deployment

According to Kubernetes website, Kubernetes is an open-source system for automating deployment, scaling, and management of containerized applications.

So Kubernetes is not a single software, but it is a system, a collection of tools to help you with container deployments. Kubernetes is all about deployment, although you can use it locally.

When deploying containers manually by manually managing servers for them (creating EC2 instances etc.), there are a couple of challenges:

1. Manual deployment of containers is hard to maintain, error-prone and annoying. There are concerns beyond security and configuration.
2. Containers might crash and might need to be replaced with new containers. Something might fail in your containerized application, making the container unusable and therefore, your application will not be accessible. In this situation you would have to monitor and restart your conatiner manually.
3. You might need more container instances upon traffic spikes. If traffic increases, your containers might be stuck finishing one task before starting the next; the next incoming request for example. Also, you might want to remove some containers if the traffic goes down. All this would have be done manually.
4. When running multiple containers on the same image to be able to handle high traffic peaks, you need a mechanism to evenly distribute the incoming traffic across multiple containers. In real-world applications you need multiple containers running based on the same image in order to be able to handle heavy loads of incoming requests.

## Why Kubernetes?

The ECS service on AWS might be able to help you with a lot of challenges mentioned above. For instance, it can automatically check the health of your contaiers, and it will automatically restart them if they crash. ECS also performs autoscaling tasks to handle traffic spikes. ECS also provides a load balancer service that will split the incoming traffic spike evenly across multiple containers it starts and maintains automatically.

However, using a service like AWS has a big disadvantage. That is, it basically locks you into itself. You should and only can configure everything based on how they are defined by AWS. There is no room for customization and you don't have fine-grained access for detailed optimization. If you decide to move from AWS to another cloud provider, your previous configurations will be of np use. So you would have to learn specific configurations and settings for the new provider. Therefore, learning Docker alone is not enough. This is where Kubernetes comes to play.

## What is Kubernetes?

With Kubernetes, we have a way of defining our deployments, our scaling of containers, and how containers should be monitored and restarted if they crash. With Kubernetes, we have a way of defining all these things independant of the cloud provider. This is because Kubernetes is an open-source system and de-factor standard for orchestrating container deployments. It can also help you with automatic deployment, scaling and load balancing, and container management.

Kubernetes allows you to write down some configuraion file where you define your desired deployment (which conatiners you want to deploy, how many instances, if they should scale up and down), and then pass this configuration with certain tools to any cloud provider (any machine configured correctly and owned by you). This macine would then pick up the configuration file to create the required resources and the deployments specified inside the configuration file.

> Kubernetes configuration files will be understood by machines that support Kubernetes. Even if the machine does not support Kubernetes, you can manually install some Kubernetes software on it.

**Kubernetes is like Docker compose for multiple machines**. So it is like Docker compose with some convenient deployment-specific features for running and managing your containerized application on a multi-machine setup.

# Modyfing Docker registry URL

In order to alter the resource from where docker is going to pull images, you should create and fill in a special file at `/etc/docker`:

```
nano /etc/docker/daemon.json
```

Put this content in the file:

```
{
"registry-mirrors": ["https://mirror-docker.runflare.com"]
}
```

And then you need to restart Docker:

```
sudo systemctl daemon-reload
sudo systemctl restart docker
```

# Troubleshoot deployment with Docker

## Docker cannot resolve metadata for an image

Mirror configuration is very likely related to the problem.

The important part of the error is:

```txt
failed to resolve source metadata for docker.io/library/node:22-alpine
```

and especially:

```txt
dial tcp ... i/o timeout
```

This means Docker could not fetch metadata for the base image from the registry within the timeout period.

Your mirror configuration may be:

- slow
- incomplete
- temporarily down
- incompatible with Docker BuildKit
- not properly serving the `node:22-alpine` manifest

because Docker is still attempting to access:

```txt
https://registry-1.docker.io
```

instead of fully using the mirror.

---

### First Thing to Check

Run:

```bash
docker info
```

Look for:

```txt
Registry Mirrors:
 https://mirror-docker.runflare.com/
```

If you do not see it, Docker daemon did not reload the config.

After editing `/etc/docker/daemon.json`, you must run:

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

---

### Another Important Issue: BuildKit

Modern `docker compose build` uses BuildKit by default.

BuildKit sometimes bypasses registry mirrors or behaves differently from classic Docker pulls.

That is why:

```bash
docker pull node:22-alpine
```

may work,

but:

```bash
docker compose build
```

fails.

---

### Quick Test

Try pulling manually:

```bash
docker pull node:22-alpine
```

If this ALSO fails:

- your mirror/network is the problem.

If this succeeds:

- the problem is probably BuildKit.

---

### Easiest Fix: Disable BuildKit

Try:

```bash
DOCKER_BUILDKIT=0 docker compose build
```

or:

```bash
export DOCKER_BUILDKIT=0
docker compose build
```

If that fixes it, then the issue is BuildKit + mirror interaction.

---

### Better Solution: Pre-pull the Base Image

On the server:

```bash
docker pull node:22-alpine
```

Then build:

```bash
docker compose build
```

Docker will reuse the local image cache.

---

### Another Good Solution: Use a Different Mirror

Some unofficial mirrors are unreliable.

Commonly used mirrors:

#### Huawei Cloud

```json
{
  "registry-mirrors": ["https://<your-id>.mirror.swr.myhuaweicloud.com"]
}
```

#### Aliyun

```json
{
  "registry-mirrors": ["https://<your-id>.mirror.aliyuncs.com"]
}
```

#### DaoCloud

```json
{
  "registry-mirrors": ["https://docker.m.daocloud.io"]
}
```

Then restart Docker:

```bash
sudo systemctl restart docker
```

---

### Another Option: Use a Different Base Image

Sometimes Alpine manifests are slower through mirrors.

Try changing:

```dockerfile
FROM node:22-alpine
```

to:

```dockerfile
FROM node:22
```

or:

```dockerfile
FROM node:20-alpine
```

Then rebuild.

## Entryfile problem

Sometimes when you run your development docker setup, you get this error about your entrypoint file:

```
Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "docker-entrypoint.dev.sh": executable file not found in $PATH
```

That happens because `docker-entrypoint.dev.sh` is not in the container's `$PATH`.

If you are already copying everything from your local machine into your docker image using `COPY . .`, than you probably have this:

```
ENTRYPOINT ["docker-entrypoint.dev.sh"]
```

You need to change this to:

```
ENTRYPOINT ["./docker-entrypoint.dev.sh"]
```

assuming that you `WORKDIR` is set to `/app`

## Getting into a container with terminal

To get an interactive shell inside a running container:

```bash
docker compose exec <service-name> bash
```

Notes:

- `<service-name>` is the name from your `docker-compose.yml` (not the container name), e.g. `docker compose exec web bash`.
- If the image has no `bash` (e.g. Alpine-based), use `sh`:
  ```bash
  docker compose exec <service-name> sh
  ```
- To run as a specific user: `docker compose exec -u root <service-name> bash`
- To find service names: `docker compose ps`

Alternatively, with plain Docker: `docker exec -it <container-name> bash`.

# Docker Swarm

**Docker Swarm is Docker's built-in container orchestration solution.** It allows you to manage multiple Docker hosts as a single cluster and deploy, scale, distribute, and maintain containers across those machines.

Think of it as a way to move from running Docker containers on one server to managing containerized applications across multiple servers.

Let's break it down from a software engineering perspective.

## **1. The problem Docker Swarm solves**

Suppose you've developed a REST API using Go, Gin, and PostgreSQL.

You have a Docker Compose configuration:

```
services:
  api:
    build: .
    ports:
      - "8080:8080"

  db:
    image: postgres:18
    volumes:
      - postgres_data:/var/lib/postgresql

volumes:
  postgres_data:
```

You deploy this application to a VPS.

Everything works fine.

But imagine your application becomes popular, and one server is no longer sufficient. You want to:

- Run multiple instances of your API.
- Distribute incoming requests between those instances.
- Automatically restart containers if they crash.
- Deploy new versions without significant downtime.
- Run containers across multiple physical or virtual machines.

Docker Engine and Docker Compose alone don't provide a complete solution for managing this distributed environment.

This is where container orchestration comes in.

## **2. What is container orchestration?**

Container orchestration is the automated management of containers across one or more machines.

An orchestration system typically handles:

| Responsibility    | Description                                                    |
| ----------------- | -------------------------------------------------------------- |
| Scheduling        | Decides which machine should run a container.                  |
| Scaling           | Increases or decreases the number of running instances.        |
| Load balancing    | Distributes incoming requests across instances.                |
| Self-healing      | Restarts failed containers or replaces unhealthy instances.    |
| Service discovery | Allows containers to find and communicate with other services. |
| Rolling updates   | Deploys new versions gradually.                                |
| Desired state     | Continuously tries to maintain the configuration you declared. |

Docker Swarm provides these capabilities.

## **3. How Docker Swarm works**

Docker Swarm turns multiple Docker hosts into a cluster.

[Automating & scaling application infrastructure with Docker Swarm and AWS | by Aalok Trivedi | Medium](https://images.openai.com/static-rsc-4/Gz06BJViIOE-Fo4kd96mMXAWOwbaxoeVKeBSNhdYjiNBrzO25yj0z4fLl-oWJeeAlkZHESAWi2TNLdTwENpF_WdC04PSvk-sPWyXyPMoO65mImkd2VuHYTfYeTHWSyVdjDnc66FoCaIKZuQb9PnWcDMu0c0aP_bnb-zN5KqOPFc?purpose=inline)

[medium.com](https://medium.com/%40aaloktrivedi/automating-scaling-application-infrastructure-with-docker-swarm-and-aws-197e7cb326f9?utm_source=chatgpt.com)

There are two primary types of nodes:

### **Manager nodes**

Manager nodes control the cluster.

Their responsibilities include:

- Managing the cluster's state.
- Scheduling workloads.
- Managing services.
- Maintaining cluster membership.
- Assigning tasks to worker nodes.

A manager can also run application containers.

### **Worker nodes**

Worker nodes execute the tasks assigned by managers.

They receive instructions from managers and run the required containers.

For example, imagine you have three VPS machines:

**Server 1 — Manager**

Cluster management and scheduling

**Server 2**

Worker

API containers

**Server 3**

Worker

API containers

The manager coordinates the cluster, while the workers execute application workloads.

For production, you would generally use three or more manager nodes to provide manager availability if one machine fails.

## **4. Important Docker Swarm concepts**

There are a few concepts worth understanding.

**Cluster**

A collection of Docker hosts participating in a Swarm.

**Node**

An individual machine in the cluster. It can be a manager or worker.

**Service**

A declaration describing how you want a particular application to run.

For example:

- Which Docker image to use.
- How many replicas to run.
- Which ports to expose.
- Which networks to connect to.
- What resources the containers can consume.

**Task**

The smallest scheduling unit in Docker Swarm. A task represents an instance of a service and runs a container.

For example, if you declare an API service with three replicas, Swarm creates three tasks.

**Overlay network**

A network that allows containers running on different Docker hosts to communicate with each other.

## **5. Let's actually use Docker Swarm**

One of the nice things about Docker Swarm is that it is integrated into Docker Engine. You don't need to install a separate orchestration platform.

Let's walk through a small example.

### **Step 1: Initialize a Swarm**

On your first server:

```
docker swarm init
```

This machine becomes the manager.

Docker will output a command similar to:

```
docker swarm join \
  --token SWMTKN-1-xxxxx \
  192.168.1.10:2377
```

You execute this command on other servers to join them to the cluster.

### **Step 2: Create a service**

Let's deploy an Nginx service:

```
docker service create \
  --name nginx \
  --replicas 3 \
  --publish 80:80 \
  nginx:latest
```

Notice something interesting:

We're not using `docker run`.

We're using `docker service create`.

This tells Swarm to create a service with three replicas.

Swarm decides where those three containers should run.

### **Step 3: Inspect the service**

```
docker service ls
```

Example output:

```
ID       NAME    MODE        REPLICAS
abc123   nginx   replicated  3/3
```

You can inspect individual tasks:

```
docker service ps nginx
```

This shows which nodes are running the containers.

### **Step 4: Scale the service**

Suppose you need five API instances instead of three.

```
docker service scale nginx=5
```

Docker Swarm schedules the additional tasks automatically.

You don't need to manually connect to individual servers and run containers.

### **Step 5: Update the service**

Suppose you want to deploy a newer Nginx version:

```
docker service update \
  --image nginx:1.28 \
  nginx
```

Swarm can update replicas gradually instead of replacing all containers simultaneously.

You can configure the update behavior, including parallelism and delay.

### **Step 6: Remove the service**

```
docker service rm nginx
```

This removes the service and its associated tasks.

## **6. Docker Swarm vs Docker Compose**

This is particularly important because you've been using Docker Compose to deploy your Go and Next.js projects.

They solve different problems.

| Feature              | Docker Compose                        | Docker Swarm             |
| -------------------- | ------------------------------------- | ------------------------ |
| Container management | Yes                                   | Yes                      |
| Multiple services    | Yes                                   | Yes                      |
| Multiple replicas    | Limited/manual                        | Built-in                 |
| Multiple machines    | No native orchestration               | Yes                      |
| Automatic scheduling | No                                    | Yes                      |
| Self-healing         | Limited to container restart policies | Service reconciliation   |
| Rolling updates      | No built-in orchestration             | Yes                      |
| Load balancing       | Not built in                          | Built-in service routing |
| Configuration        | YAML                                  | YAML / CLI               |

Interestingly, Docker Swarm can use a Compose-style YAML file for deploying applications.

For example:

```
services:
  api:
    image: my-go-api:latest

    ports:
      - "8080:8080"

    deploy:
      replicas: 3

      restart_policy:
        condition: on-failure

      update_config:
        parallelism: 1
        delay: 10s

volumes:
  postgres_data:
```

You can deploy this stack using:

```
docker stack deploy -c compose.yaml myapp
```

Notice that `deploy` contains Swarm-specific configuration.

Also, not every Docker Compose feature behaves identically when deployed as a Swarm stack.

## **7. Docker Swarm vs Kubernetes**

You will probably encounter Kubernetes when studying backend engineering and DevOps.

Both are container orchestration platforms, but they have different philosophies and ecosystems.

[Docker Swarm: The Simplest Container Orchestrator](https://images.openai.com/static-rsc-4/wvZWEnA2TqEJbEO_y0AxzWJQKY6Al9JpVhFQPBgsvPz8ipuKk-PxozT26_52YfJQsbH4luFUUVQUk8fTkk3gXghelwzy4Re_GCEmsMxXBeKDtByWHr0ubMOPugp_mHezsi44y8RJa8IfKEvJSVXvSQXLo8ltKB6ayM01RMh4jGE?purpose=inline)

**Docker Swarm**

- Built into Docker Engine.
- Relatively simple.
- Easier to get started with.
- Smaller ecosystem.

[В Kubernetes 1.7 улучшили безопасность, работу со stateful-приложениями и расширяемость — Новости (nixp.ru)](https://images.openai.com/static-rsc-4/9KCwC0nm_8OaEVBdMAHk5XnC5ri01y18ERWGHf7UADJAnPJu-0AmpyOuXsvq4j3gj8so6CwymhYFOXmErHSXj0F0TJfdirIiUi93gWFzTmnfgFpepXdJVTmGw2A0fGgR03MaW4KXtZEYawE1YlEAle-DvCkxcEvIeenfFQ_0XEQ?purpose=inline)

**Kubernetes**

- Independent orchestration platform.
- More extensive architecture.
- Rich ecosystem.
- Widely adopted in large-scale infrastructure.

| Feature             | Docker Swarm      | Kubernetes    |
| ------------------- | ----------------- | ------------- |
| Learning curve      | Lower             | Higher        |
| Setup complexity    | Relatively simple | More involved |
| Scaling             | Yes               | Yes           |
| Self-healing        | Yes               | Yes           |
| Rolling deployments | Yes               | Yes           |
| Ecosystem           | Smaller           | Much larger   |
| Enterprise adoption | Less common       | Very common   |

Kubernetes has become the dominant general-purpose container orchestration platform in many production environments.

Docker Swarm is still useful, particularly for smaller clusters and relatively straightforward deployments.

## **8. When should you learn Docker Swarm?**

Considering your current experience with Docker Compose, PostgreSQL, Go APIs, and deploying Next.js applications to VPS servers, I'd approach it this way:

1. **Master Docker and Docker Compose first.** Understand images, containers, networks, volumes, health checks, and multi-stage builds.
2. **Understand container orchestration concepts.** Learn scheduling, replicas, service discovery, load balancing, and desired state.
3. **Experiment with Docker Swarm.** Create a small cluster using multiple Linux VMs.
4. **Learn Kubernetes afterward.** Its concepts will become much easier to understand once you know what orchestration actually solves.

One important distinction: You don't need Docker Swarm just because you want to run multiple containers. Docker Compose is perfectly sufficient for many single-server applications.

**My recommendation:** Learn the concepts behind Docker Swarm, but prioritize Kubernetes if your longer-term goal is to become a backend engineer who can also handle production infrastructure.

The most valuable thing to understand is not the Swarm CLI itself, but the architectural problem it solves: **how to reliably operate distributed applications consisting of many containers across multiple machines.**
