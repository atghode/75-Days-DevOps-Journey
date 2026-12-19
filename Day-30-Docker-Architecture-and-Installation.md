# Day 30 – Docker Architecture and Installation

## 77-Day DevOps Learning Challenge

### Objective

Understand Docker fundamentals, containerization, Docker architecture, Docker Engine installation on RHEL 9, container management and basic troubleshooting.

---

## 1. Introduction to Docker

Docker is a containerization platform that allows developers and DevOps engineers to build, package, distribute and run applications inside containers.

A container packages:

- Application code
- Runtime
- Libraries
- Dependencies
- Application configuration

Docker containers share the host operating system's kernel.

### Benefits of Docker

- Lightweight
- Faster application deployment
- Consistent application environments
- Application portability
- Resource efficiency
- Application isolation
- Easy scalability
- CI/CD integration

---

## 2. What is Containerization?

Containerization is the process of packaging an application and its dependencies into an isolated environment called a container.

### Traditional Deployment

- Install applications directly on the server.
- Manage dependencies individually.
- Application conflicts may occur.
- Environment differences may cause failures.

### Containerized Deployment

- Package applications into Docker images.
- Run applications inside isolated containers.
- Manage dependencies consistently.
- Deploy the same image across compatible environments.

---

## 3. Docker vs Virtual Machine

| Parameter | Virtual Machine | Docker Container |
|---|---|---|
| Operating System | Separate guest OS | Shared host kernel |
| Resource Consumption | Higher | Lower |
| Startup Time | Seconds to minutes | Usually seconds or less |
| Size | Generally GBs | MBs to GBs |
| Isolation | Hardware-level virtualization | OS-level isolation |
| Management | Hypervisor | Container runtime |
| Portability | VM dependent | Image dependent |

### Key Takeaway

Docker containers are generally more lightweight than virtual machines because they do not require a separate guest operating system kernel.

---

## 4. Docker Architecture

Docker follows a client-server architecture.

### Architecture Flow

```text
Docker Client
      |
      v
Docker REST API
      |
      v
Docker Daemon (dockerd)
      |
      +---- Docker Images
      |
      +---- Docker Containers
      |
      +---- Docker Networks
      |
      +---- Docker Volumes
      |
      v
Docker Registry
```

### 4.1 Docker Client

The Docker client is a command-line interface used to communicate with the Docker daemon.

Examples:

```bash
docker version
docker images
docker ps
docker run nginx
```

### 4.2 Docker Daemon

Docker daemon is a background service responsible for managing Docker objects.

Process name:

```bash
dockerd
```

Responsibilities:

- Create containers.
- Start and stop containers.
- Manage Docker images.
- Manage networks.
- Manage volumes.
- Communicate with registries.

### 4.3 Docker REST API

The Docker REST API provides communication between the Docker client and Docker daemon.

### 4.4 Docker Engine

Docker Engine is the software responsible for building and running containers.

Major components:

- Docker CLI
- Docker API
- Docker daemon
- containerd
- runc

### 4.5 Docker Registry

A Docker registry stores and distributes container images.

Examples:

- Docker Hub
- Amazon ECR
- Azure Container Registry (ACR)
- Google Artifact Registry
- Private Docker Registry

---

## 5. Docker Image

A Docker image is a read-only template used to create containers.

Examples:

- Nginx
- Ubuntu
- Python
- MySQL
- Redis
- Jenkins

### Download an Image

```bash
sudo docker pull nginx
```

### List Images

```bash
sudo docker images
```

### Inspect an Image

```bash
sudo docker image inspect nginx
```

### Image Tags

```text
nginx:latest
nginx:alpine
```

- Repository: nginx
- Tag: latest or alpine

The latest tag does not necessarily represent the newest available version.

---

## 6. Docker Container

A Docker container is an instance of a Docker image.

One image can create multiple containers.

### Image vs Container

| Docker Image | Docker Container |
|---|---|
| Read-only template | Runnable instance |
| Contains application dependencies | Executes application processes |
| Reusable | Has its own writable layer |
| Stored locally | Running or stopped |

### Create and Run a Container

```bash
sudo docker run -d --name my-nginx nginx
```

### Command Explanation

- `run` – Create and start a container.
- `-d` – Run in detached mode.
- `--name` – Assign a container name.
- `my-nginx` – Container name.
- `nginx` – Docker image.

---

## 7. Docker Container Lifecycle

```text
Docker Image
     |
     v
docker create
     |
     v
Created
     |
     v
docker start
     |
     v
Running
     |
     v
docker stop
     |
     v
Exited
     |
     v
docker rm
     |
     v
Removed
```

### Lifecycle Commands

```bash
sudo docker create --name test-nginx nginx
sudo docker start test-nginx
sudo docker stop test-nginx
sudo docker restart test-nginx
sudo docker rm test-nginx
```

---

## 8. Practical Environment

- Host OS: Windows 10
- Virtualization: Hyper-V
- Guest OS: RHEL 9
- RAM: 2 GB
- CPU: 1 vCPU
- Container Platform: Docker Engine

---

## 9. Docker Installation on RHEL 9

### Step 1: Verify Operating System

```bash
cat /etc/redhat-release
uname -m
```

### Step 2: Check Existing Container Packages

```bash
rpm -qa | grep -E 'docker|podman|containerd|runc'
```

Review existing packages before making changes.

### Step 3: Install DNF Plugins

```bash
sudo dnf install -y dnf-plugins-core
```

### Step 4: Add Docker Repository

```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```

### Step 5: Verify Repository

```bash
sudo dnf repolist | grep docker
```

### Step 6: Install Docker Engine

```bash
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Installed Packages

| Package | Purpose |
|---|---|
| docker-ce | Docker Engine |
| docker-ce-cli | Docker CLI |
| containerd.io | Container runtime |
| docker-buildx-plugin | Advanced image building |
| docker-compose-plugin | Multi-container management |

### Step 7: Start and Enable Docker

```bash
sudo systemctl enable --now docker
```

### Step 8: Verify Docker Service

```bash
sudo systemctl status docker
```

### Step 9: Verify Docker Version

```bash
sudo docker --version
sudo docker version
```

### Step 10: Run Hello World

```bash
sudo docker run hello-world
```

Expected output:

```text
Hello from Docker!
```

This confirms that Docker can successfully download and run a test container.

---

## 10. Basic Docker Commands

### Docker Information

```bash
sudo docker info
```

### Download Images

```bash
sudo docker pull nginx
sudo docker pull ubuntu
```

### List Images

```bash
sudo docker images
```

### List Running Containers

```bash
sudo docker ps
```

### List All Containers

```bash
sudo docker ps -a
```

### Create and Run Container

```bash
sudo docker run -d --name my-nginx nginx
```

### Stop Container

```bash
sudo docker stop my-nginx
```

### Start Container

```bash
sudo docker start my-nginx
```

### Restart Container

```bash
sudo docker restart my-nginx
```

### View Container Logs

```bash
sudo docker logs my-nginx
```

### Follow Live Logs

```bash
sudo docker logs -f my-nginx
```

### Access Container Shell

```bash
sudo docker exec -it my-nginx /bin/bash
```

### Inspect Container

```bash
sudo docker inspect my-nginx
```

### Monitor Container Resources

```bash
sudo docker stats
```

### Remove Container

```bash
sudo docker stop my-nginx
sudo docker rm my-nginx
```

### Remove Image

```bash
sudo docker rmi nginx
```

Remove dependent containers before removing the image.

---

## 11. Docker Port Mapping

Port mapping allows external requests to reach an application running inside a container.

### Syntax

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

### Practical Example

```bash
sudo docker run -d --name web-server -p 8080:80 nginx
```

### Port Mapping Flow

```text
Client Request
      |
      v
RHEL Host Port 8080
      |
      v
Docker Container Port 80
      |
      v
Nginx Web Server
```

### Verify Container

```bash
sudo docker ps
```

### Test Web Server

```bash
curl http://localhost:8080
```

Expected output:

```html
<title>Welcome to nginx!</title>
```

### Cleanup

```bash
sudo docker stop web-server
sudo docker rm web-server
```

---

## 12. Docker Image Layers

Docker images are built using multiple read-only layers.

Benefits:

- Layer reuse
- Reduced storage consumption
- Faster image downloads
- Faster image builds

Each container receives its own writable layer.

---

## 13. Docker Hub

Docker Hub is a container image registry service used to store and distribute Docker images.

### Common Docker Hub Images

- Ubuntu
- Nginx
- Python
- MySQL
- Jenkins
- Redis

### Pull an Image

```bash
sudo docker pull nginx:alpine
```

---

## 14. Docker Volume

Docker volumes provide persistent storage for container data.

Without persistent storage, data stored only in a container's writable layer is lost when the container is removed.

### List Volumes

```bash
sudo docker volume ls
```

Detailed volume management will be covered in Day 31.

---

## 15. Docker Network

Docker networks enable communication between containers and other systems, depending on their configuration.

### List Networks

```bash
sudo docker network ls
```

Detailed Docker networking will be covered in Day 31.

---

## 16. Common Docker Troubleshooting

### Issue 1: Docker Daemon Not Running

Error:

```text
Cannot connect to the Docker daemon
```

Check:

```bash
sudo systemctl status docker
```

Start:

```bash
sudo systemctl start docker
```

### Issue 2: Container Exits Immediately

Check:

```bash
sudo docker ps -a
sudo docker logs container_name
```

Possible reason:

The main container process has completed or failed.

### Issue 3: Container Name Already Exists

Check:

```bash
sudo docker ps -a
```

Start the existing container or remove it if no longer required.

### Issue 4: Port Already Allocated

Check:

```bash
sudo docker ps
sudo ss -lnt
```

Use an available host port.

```bash
sudo docker run -d --name web2 -p 8081:80 nginx
```

### Issue 5: Permission Denied

For this lab, use sudo:

```bash
sudo docker ps
```

---

## 17. Docker Integration with CI/CD

### DevOps Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Build and Test Application
    |
    v
Build Docker Image
    |
    v
Push Image to Registry
    |
    v
Deploy Docker Container
```

Docker helps DevOps teams maintain consistent application environments throughout the CI/CD lifecycle.

---

## 18. Practical Assignment Checklist

### Section A – Installation

- [ ] Verify RHEL version.
- [ ] Check existing container packages.
- [ ] Install DNF plugins.
- [ ] Add official Docker repository.
- [ ] Verify Docker repository.
- [ ] Install Docker Engine.
- [ ] Start Docker service.
- [ ] Enable Docker at boot.
- [ ] Verify Docker version.
- [ ] Run hello-world.

### Section B – Docker Images

- [ ] Pull Nginx image.
- [ ] Pull Ubuntu image.
- [ ] List local images.
- [ ] Inspect an image.
- [ ] Understand image tags.

### Section C – Container Management

- [ ] Create an Nginx container.
- [ ] Run a container in detached mode.
- [ ] List running containers.
- [ ] List all containers.
- [ ] Stop a container.
- [ ] Start a container.
- [ ] Restart a container.
- [ ] View container logs.
- [ ] Execute a shell inside a container.
- [ ] Inspect a container.

### Section D – Web Server and Troubleshooting

- [ ] Run Nginx with port mapping.
- [ ] Test Nginx using curl.
- [ ] Monitor container resource usage.
- [ ] Check Docker service status.
- [ ] Remove a stopped container.
- [ ] Remove an unused image.
- [ ] Review container lifecycle.
- [ ] Verify Docker Compose version.
- [ ] Review Docker information.
- [ ] Document practical commands and observations.

---

## 19. Key Learning Outcomes

- Understood Docker architecture.
- Learned containerization fundamentals.
- Understood Docker vs Virtual Machines.
- Learned Docker Engine installation on RHEL 9.
- Practiced Docker image management.
- Learned container lifecycle management.
- Understood Docker port mapping.
- Learned container monitoring and troubleshooting.
- Understood Docker integration with Jenkins CI/CD.

---

## 20. Interview Questions

1. What is Docker?
2. What is containerization?
3. What is the difference between Docker and Virtual Machines?
4. What is Docker architecture?
5. What is Docker daemon?
6. What is the difference between an image and a container?
7. What is Docker Hub?
8. What is the difference between docker run and docker start?
9. What is the difference between docker exec and docker run?
10. How does Docker integrate with Jenkins?

---

## 21. References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Engine Installation on RHEL](https://docs.docker.com/engine/install/rhel/)
- [Docker Hub](https://hub.docker.com/)
- [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)

---

## 22. Learning Progress

| Day | Topic | Status |
|---|---|---|
| Day 29 | Jenkins Pipeline and Jenkinsfile | Completed |
| Day 30 | Docker Architecture and Installation | In Progress |
| Day 31 | Dockerfile, Volumes, Networks and Docker Compose | Upcoming |

**Overall Progress:** 29/77 Days (37.7%)

**Day 30 Practical:** Pending confirmation

**Day 30 Knowledge Test:** Pending

---

## Next Learning Topic

**Day 31 – Dockerfile, Volumes, Networks and Docker Compose**

---

## Author

DevOps 77-Day Learning Challenge

#DevOps #Docker #DockerEngine #Containerization #RHEL9 #Linux #Jenkins #CICD #DockerHub #CloudComputing #HandsOnLearning #77DaysOfDevOps
