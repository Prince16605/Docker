# Docker Learning Notes & Hands-on Guide

A beginner-friendly Docker learning repository covering container
fundamentals, images, Dockerfiles, Docker Hub, container networking,
volumes, Docker Compose, and Docker Swarm.

> **Purpose:** Personal learning, command practice, revision, and
> interview preparation.
>
> **Environment in the original class notes:** Amazon Linux / Ubuntu
> examples. Commands may need small changes depending on your Linux
> distribution and Docker version.

------------------------------------------------------------------------

## Contents

-   [1. Virtualization Basics](#1-virtualization-basics)
-   [2. Docker Fundamentals](#2-docker-fundamentals)
-   [3. Images, Containers, and
    Registries](#3-images-containers-and-registries)
-   [4. Install and Verify Docker](#4-install-and-verify-docker)
-   [5. Essential Container Commands](#5-essential-container-commands)
-   [6. Container Networking and Port
    Mapping](#6-container-networking-and-port-mapping)
-   [7. Volumes and Bind Mounts](#7-volumes-and-bind-mounts)
-   [8. Dockerfile](#8-dockerfile)
-   [9. Build, Run, and Push an Image](#9-build-run-and-push-an-image)
-   [10. Docker Compose](#10-docker-compose)
-   [11. Docker Swarm](#11-docker-swarm)
-   [12. Image and Container Workflow
    Diagrams](#12-image-and-container-workflow-diagrams)
-   [13. Troubleshooting Commands](#13-troubleshooting-commands)
-   [14. Practice Tasks](#14-practice-tasks)
-   [15. Quick Revision](#15-quick-revision)

------------------------------------------------------------------------

## 1. Virtualization Basics

**Virtualization** is the process of creating multiple virtual machines
(VMs) using a hypervisor.

A **hypervisor** is software that creates and manages virtual machines.

### Advantages

1.  Reduced capital and operating costs.
2.  Minimized or eliminated downtime.
3.  Improved IT productivity and efficiency.

### Disadvantages

1.  Setup and management can take time.
2.  Resources can be wasted if VMs are oversized or underused.
3.  Applications may behave differently across environments.

### Types of virtualization

-   Desktop virtualization
-   Application virtualization
-   Server virtualization
-   Storage virtualization
-   Network virtualization
-   OS virtualization
-   Hardware virtualization

### Types of hypervisors

  -----------------------------------------------------------------------
  Type                    Description             Examples
  ----------------------- ----------------------- -----------------------
  Type 1                  Runs directly on the    VMware ESXi, Xen, KVM
                          host hardware           
                          (bare-metal)            

  Type 2                  Runs as software on a   Oracle VirtualBox
                          host operating system   
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Docker Fundamentals

**Docker** is an open platform for developing, shipping, and running
applications in containers.

A **container** is a runnable instance of a Docker image. It packages an
application and its dependencies so it can run consistently in different
environments.

### Important Docker terms

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Docker Engine                       The runtime that builds and runs
                                      containers

  Dockerfile                          Text file containing image-build
                                      instructions

  Image                               Read-only template used to create
                                      containers

  Container                           Running or stopped instance of an
                                      image

  Registry                            Service that stores and distributes
                                      images

  Docker Hub                          A public Docker image registry

  Docker Compose                      Tool for defining and running
                                      multi-container applications

  Docker Swarm                        Docker's native cluster and service
                                      orchestration mode
  -----------------------------------------------------------------------

### Why use containers?

-   Lightweight compared with full virtual machines.
-   Fast to create and start.
-   Images can be reused.
-   Application dependencies are packaged together.
-   Containers are isolated from one another.

### Limitations to consider

-   GUI-heavy workloads may be less convenient in containers.
-   Large container environments need orchestration and monitoring.
-   Containers share the host kernel, so they are not the same as full
    virtual machines.
-   Platform compatibility depends on image architecture, operating
    system, and runtime support; it is not accurate to say that every
    Windows image is automatically incompatible with Linux and vice
    versa.

------------------------------------------------------------------------

## 3. Images, Containers, and Registries

Docker images are stored in registries.

-   **Public registry:** Images can be accessed publicly.
-   **Private registry:** Access is restricted.
-   **Docker Hub:** A commonly used public registry.

Common image workflow:

1.  Write a Dockerfile.
2.  Build an image.
3.  Run a container from the image.
4.  Tag the image.
5.  Push it to a registry.
6.  Pull it on another machine and run a new container.

``` bash
# Download an image
docker pull ubuntu:22.04

# Upload an image (after tagging and logging in)
docker push YOUR_DOCKERHUB_USERNAME/my-image:latest
```

------------------------------------------------------------------------

## 4. Install and Verify Docker

> Use the installation method recommended for your Linux distribution.
> The commands below reflect the package-manager style in the supplied
> class notes; package availability differs between Amazon Linux
> versions.

### Amazon Linux / yum-based example

``` bash
sudo yum install -y docker
sudo systemctl enable --now docker
```

### Verify installation and service status

``` bash
docker --version
docker -v
sudo systemctl status docker
```

### Start, stop, and enable Docker

``` bash
sudo systemctl start docker
sudo systemctl stop docker
sudo systemctl restart docker
sudo systemctl enable docker
```

On some systems, use `dnf` instead of `yum`, or follow the official
Docker Engine installation guide for that distribution.

------------------------------------------------------------------------

## 5. Essential Container Commands

### Images

``` bash
# List local images
docker images
docker image ls

# Download images
docker pull ubuntu
docker pull ubuntu:22.04

# Remove an image (only when no dependent container prevents it)
docker rmi IMAGE_NAME_OR_ID
```

### Containers

``` bash
# Run a container
docker run ubuntu:22.04

# Run interactively and open a shell
docker run -it ubuntu:22.04 bash

# Run in detached mode with a name
docker run -d --name web-demo nginx

# List running containers
docker ps

# List all containers, including stopped ones
docker ps -a

# Start and stop
docker start CONTAINER_ID_OR_NAME
docker stop CONTAINER_ID_OR_NAME

# Open a shell inside a running container
docker exec -it CONTAINER_ID_OR_NAME bash

# View container output
docker logs CONTAINER_ID_OR_NAME
docker logs -f CONTAINER_ID_OR_NAME

# Rename a container
docker rename OLD_NAME NEW_NAME

# Remove a stopped container
docker rm CONTAINER_ID_OR_NAME

# Force-remove a running or stopped container
docker rm -f CONTAINER_ID_OR_NAME
```

### `docker run` behavior

A container runs its configured main process. If that process finishes,
the container exits. For a temporary interactive shell, use `-it`; for a
long-running service, use a service image such as Nginx or Apache and
run it in detached mode.

``` bash
docker run -it --name ubuntu-lab ubuntu:22.04 bash
```

To leave the shell and stop the container, type `exit`. To detach from a
container while leaving it running, use `Ctrl + P`, then `Ctrl + Q`.

### Resource usage and system information

``` bash
docker stats
docker stats CONTAINER_ID_OR_NAME
docker info
```

### Cleanup

``` bash
# Remove stopped containers, unused networks, dangling images and build cache
docker system prune

# More aggressive cleanup: also removes unused images
docker system prune -a
```

Review what will be removed before confirming cleanup. Avoid cleanup
commands on shared or production hosts unless you understand their
impact.

------------------------------------------------------------------------

## 6. Container Networking and Port Mapping

Port mapping makes a service inside a container reachable through a port
on the Docker host.

Syntax:

``` bash
docker run -d --name web -p HOST_PORT:CONTAINER_PORT nginx
```

Example:

``` bash
docker run -d --name nginx-web -p 8080:80 nginx
```

Open:

``` text
http://HOST_PUBLIC_IP:8080
```

For a cloud VM, also allow the host port in its firewall or cloud
security group. `EXPOSE` in a Dockerfile documents a container port; it
does not itself publish the port or open a cloud firewall rule.

### Useful commands

``` bash
docker port nginx-web
docker ps
docker logs nginx-web
```

------------------------------------------------------------------------

## 7. Volumes and Bind Mounts

A bind mount connects a directory on the host machine to a directory
inside the container.

``` bash
docker run -it --name volume-lab \
  -v /host/path:/container/path \
  ubuntu:22.04 bash
```

Example:

``` bash
mkdir -p "$HOME/docker-data"

docker run -it --name ubuntu-volume \
  -v "$HOME/docker-data:/data" \
  ubuntu:22.04 bash
```

Inside the container:

``` bash
echo "Hello from container" > /data/hello.txt
```

On the host, check:

``` bash
cat "$HOME/docker-data/hello.txt"
```

**Remember:** A bind mount uses a host path. A Docker-managed named
volume is different and is usually preferred for persistent application
data.

------------------------------------------------------------------------

## 8. Dockerfile

A **Dockerfile** is a text file containing instructions used to build a
Docker image. The conventional filename is `Dockerfile` (capital D, no
extension).

### Common instructions

  -----------------------------------------------------------------------
  Instruction                         Purpose
  ----------------------------------- -----------------------------------
  `FROM`                              Selects the base image

  `WORKDIR`                           Sets the working directory

  `RUN`                               Executes commands while building
                                      the image

  `COPY`                              Copies files from the build context
                                      into the image

  `ADD`                               Copies files and has additional
                                      archive/URL behavior; prefer `COPY`
                                      for ordinary file copying

  `ENV`                               Sets environment variables

  `ARG`                               Defines build-time variables

  `EXPOSE`                            Documents the port the application
                                      listens on

  `CMD`                               Supplies the default
                                      command/arguments when a container
                                      starts

  `ENTRYPOINT`                        Defines the main executable for the
                                      container

  `LABEL`                             Adds image metadata
  -----------------------------------------------------------------------

`RUN` is executed during image build. `CMD` and `ENTRYPOINT` define what
runs when a container starts.

### Example: simple Ubuntu image

Create a file named `Dockerfile`:

``` dockerfile
FROM ubuntu:22.04

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY . .

CMD ["bash"]
```

Build and run:

``` bash
docker build -t ubuntu-learning:1.0 .
docker run -it --name ubuntu-lab ubuntu-learning:1.0
```

### Example: Nginx static website

Project structure:

``` text
docker-nginx-demo/
├── Dockerfile
└── index.html
```

`index.html`:

``` html
<h1>Hello from my Docker container!</h1>
<p>My first Dockerfile-based web application.</p>
```

`Dockerfile`:

``` dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Build, run, and test:

``` bash
docker build -t my-nginx-site:1.0 .
docker run -d --name my-nginx-site -p 8080:80 my-nginx-site:1.0
curl http://localhost:8080
```

### Shell form and exec form

Shell form:

``` dockerfile
CMD echo "Hello Docker"
```

Exec form:

``` dockerfile
CMD ["echo", "Hello Docker"]
```

Exec form is generally preferred for `CMD` and `ENTRYPOINT` because it
avoids an unnecessary shell process.

------------------------------------------------------------------------

## 9. Build, Run, and Push an Image

### Step 1: Build

Run this from the directory containing the Dockerfile:

``` bash
docker build -t my-app:1.0 .
```

### Step 2: Run

``` bash
docker run -d --name my-app-container my-app:1.0
```

### Step 3: Log in to Docker Hub

``` bash
docker login
```

### Step 4: Tag the image

``` bash
docker tag my-app:1.0 YOUR_DOCKERHUB_USERNAME/my-app:1.0
```

### Step 5: Push

``` bash
docker push YOUR_DOCKERHUB_USERNAME/my-app:1.0
```

### Step 6: Pull on another machine

``` bash
docker pull YOUR_DOCKERHUB_USERNAME/my-app:1.0
docker run -d --name my-app-from-hub YOUR_DOCKERHUB_USERNAME/my-app:1.0
```

Do not put Docker Hub passwords or access tokens in this README,
Dockerfile, or Git history.

------------------------------------------------------------------------

## 10. Docker Compose

**Docker Compose** is a tool for defining and running multi-container
applications using a YAML configuration file. Compose treats each
container configuration as a service.

### Example: two services

Create `compose.yaml`:

``` yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  ubuntu-lab:
    image: ubuntu:22.04
    command: ["sleep", "infinity"]
```

Run:

``` bash
docker compose up -d
```

Check:

``` bash
docker compose ps
docker compose logs
```

Stop and remove the Compose application:

``` bash
docker compose down
```

Run only one service:

``` bash
docker compose up -d web
```

### Example: Apache in Ubuntu

For learning, it is possible to install Apache when the container
starts. For repeatable application deployments, prefer building a custom
image with a Dockerfile.

``` yaml
services:
  apache:
    image: ubuntu:22.04
    container_name: ubuntu-apache
    ports:
      - "8080:80"
    command: >
      bash -lc "apt-get update &&
      apt-get install -y apache2 &&
      echo 'Hello from Apache in Docker' > /var/www/html/index.html &&
      apachectl -D FOREGROUND"
```

``` bash
docker compose up -d
curl http://localhost:8080
```

------------------------------------------------------------------------

## 11. Docker Swarm

**Docker Swarm** is Docker's native clustering/orchestration mode. It
groups Docker Engines into a cluster and allows services to run across
manager and worker nodes.

### Swarm node roles

-   **Manager:** Manages cluster state and schedules services.
-   **Worker:** Runs tasks assigned by managers.

### Ports from the supplied Swarm notes

  Port             Purpose
  ---------------- ------------------------------
  `22/TCP`         SSH access to Linux machines
  `2377/TCP`       Swarm cluster management
  `7946/TCP/UDP`   Node communication / gossip
  `4789/UDP`       Overlay network traffic

Configure these ports between the appropriate nodes in the
firewall/security groups. Do not expose cluster-management ports
publicly unless there is a specific, secured requirement.

### Step 1: Install and start Docker on all nodes

Use the installation method for the operating system on each node.
Example from the supplied notes:

``` bash
sudo yum install -y docker
sudo systemctl enable --now docker
```

### Step 2: Initialize the manager

Run on the manager node:

``` bash
docker swarm init --advertise-addr MANAGER_PRIVATE_IP
```

### Step 3: Get a worker join command

On the manager:

``` bash
docker swarm join-token worker
```

Run the generated `docker swarm join ...` command on each worker.

### Step 4: Verify nodes

On the manager:

``` bash
docker node ls
```

To get a manager join command:

``` bash
docker swarm join-token manager
```

### Step 5: Create a service

``` bash
docker service create \
  --name myapp \
  --replicas 2 \
  --publish published=8080,target=80 \
  nginx:alpine
```

Check the service:

``` bash
docker service ls
docker service ps myapp
```

### Step 6: Scale the service

``` bash
docker service scale myapp=3
docker service scale myapp=5
docker service scale myapp=3
```

### Step 7: Update and rollback

``` bash
docker service update \
  --image nginx:latest \
  --update-parallelism 1 \
  --update-delay 10s \
  myapp

docker service rollback myapp
```

### Step 8: Remove a service

``` bash
docker service rm myapp
```

**Learning note:** The original class notes demonstrate auto-healing by
removing a container. In Swarm, services maintain the desired replica
count; inspect tasks with `docker service ps SERVICE_NAME` and observe
how Swarm replaces failed tasks.

------------------------------------------------------------------------

## 12. Image and Container Workflow Diagrams

### Dockerfile → Image → Container → Registry → Another machine

![Dockerfile to image and container
workflow](images/docker-image-container-flow.webp)

### Pull image → Run container → Commit changes → New image

![Docker commit workflow](images/docker-commit-flow.webp)

### `docker commit`

The supplied diagram and notes also cover creating a new image from a
container:

``` bash
docker commit CONTAINER_ID_OR_NAME my-custom-image:1.0
```

You can set a default command during commit, for example:

``` bash
docker commit \
  --change='CMD ["apache2ctl","-D","FOREGROUND"]' \
  CONTAINER_ID_OR_NAME apache-custom:1.0
```

`docker commit` is useful for learning and capturing a container's
filesystem changes, but for repeatable builds and team workflows, prefer
documenting the changes in a Dockerfile.

------------------------------------------------------------------------

## 13. Troubleshooting Commands

  -----------------------------------------------------------------------
  Problem                             Commands to investigate
  ----------------------------------- -----------------------------------
  Docker command not found            `docker --version`, check
                                      installation

  Docker service stopped              `sudo systemctl status docker`,
                                      `sudo systemctl start docker`

  Container exits                     `docker ps -a`,
                                      `docker logs CONTAINER`

  Application not reachable           `docker port CONTAINER`,
                                      `docker logs CONTAINER`, check host
                                      firewall/security group

  Image missing locally               `docker images`,
                                      `docker pull IMAGE`

  Container resource usage high       `docker stats`

  Compose service not healthy / not   `docker compose ps`,
  running                             `docker compose logs SERVICE`

  Swarm task not running              `docker service ps SERVICE`,
                                      `docker node ls`
  -----------------------------------------------------------------------

Useful general checks:

``` bash
docker ps -a
docker images
docker logs CONTAINER_ID
docker inspect CONTAINER_ID
docker stats
sudo systemctl status docker
```

------------------------------------------------------------------------

## 14. Practice Tasks

Try these tasks yourself before checking the commands above.

-   [ ] Install Docker and verify the version.
-   [ ] Check whether the Docker service is running; start it if needed.
-   [ ] Pull `ubuntu:22.04` from Docker Hub.
-   [ ] Create an interactive Ubuntu container.
-   [ ] Create a container with a custom name.
-   [ ] Run an Nginx container and map host port `8080` to container
    port `80`.
-   [ ] Create a bind mount and verify that a file created in the
    container appears on the host.
-   [ ] Write a Dockerfile that installs a package and builds a custom
    image.
-   [ ] Run a container from your custom image.
-   [ ] Tag the image with your Docker Hub username and push it.
-   [ ] Write a `compose.yaml` file with two services.
-   [ ] Initialize a three-node Docker Swarm lab (one manager and two
    workers).
-   [ ] Deploy a service with two replicas and scale it to three.
-   [ ] Perform a service update and test rollback.
-   [ ] Inspect logs and troubleshoot a container that exits.

------------------------------------------------------------------------

## 15. Quick Revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  What is an image?                   A template used to create
                                      containers.

  What is a container?                A runnable instance of an image.

  What is a Dockerfile?               Instructions used to build an
                                      image.

  What does `docker pull` do?         Downloads an image from a registry.

  What does `docker push` do?         Uploads an image to a registry.

  What does `docker build` do?        Builds an image from a Dockerfile
                                      and build context.

  What does `docker run` do?          Creates and starts a container.

  What does `docker exec` do?         Runs a command inside an existing
                                      running container.

  What does `-p 8080:80` mean?        Maps host port 8080 to container
                                      port 80.

  What is Docker Compose?             Defines and runs multi-container
                                      applications.

  What is Docker Swarm?               Clusters Docker nodes and manages
                                      services.

  What is `docker commit`?            Creates an image from a container's
                                      changes.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## References

-   [Docker documentation](https://docs.docker.com/)
-   [Docker Engine
    installation](https://docs.docker.com/engine/install/)
-   [Docker Hub](https://hub.docker.com/)
-   [Dockerfile
    reference](https://docs.docker.com/reference/dockerfile/)
-   [Docker Compose documentation](https://docs.docker.com/compose/)
-   [Docker Swarm documentation](https://docs.docker.com/engine/swarm/)

------------------------------------------------------------------------

## Repository Structure

``` text
docker-learning/
├── README.md
└── images/
    ├── docker-image-container-flow.webp
    └── docker-commit-flow.webp
```

**Tip:** Keep the image files in the `images/` folder when uploading
this README to GitHub. The relative image links above will then render
correctly.
