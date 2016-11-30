##Overview
Docker is a service that allows an application to run in a "container." A Docker container can run on any computer that has Docker installed, which means that we can eliminate dependencies that come along with running an application in different environments (such as moving from staging to production).

## Getting Started with Docker
Install [Docker](https://docs.docker.com/engine/installation/windows/) on your computer.

Once you have Docker installed, we will be running the following command: 

`docker run -i -t microsoft/dotnet`

First, explore what the `-i` and `-t` arguments do with the command `docker run --help`. Then, run the command. 

This command downloads and runs a Linux image from Microsoft that is preconfigured with the dotnet environment. Once it is running, you will notice that you are in a Linux environment, and can use it as you would Linux.

To close the container, type `exit` and hit enter.

## Deploying your application to Docker
Navigate to the "Web" directory of your project.
- Create a file called `Dockerfile`

Will add more steps later...