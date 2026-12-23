# Day 31 – Dockerfile, Volumes, Networks and Docker Compose

## 77-Day DevOps Challenge

### Learning Objectives

- Understand Dockerfile and its instructions.
- Build custom Docker images.
- Understand Docker image layers and caching.
- Manage persistent storage using Docker volumes.
- Configure Docker networking.
- Deploy multi-container applications using Docker Compose.
- Troubleshoot Docker containers.

---

## 1. Dockerfile

A Dockerfile is a text file containing instructions used to build a custom Docker image.

### Docker Workflow

Dockerfile → Docker Build → Docker Image → Docker Container

### Important Dockerfile Instructions

| Instruction | Description |
|---|---|
| FROM | Defines the base image |
| RUN | Executes commands during image building |
| COPY | Copies files into the image |
| ADD | Copies files with additional capabilities |
| WORKDIR | Sets the working directory |
| EXPOSE | Documents the application port |
| CMD | Defines the default runtime command |
| ENTRYPOINT | Defines the main executable |
| ENV | Defines environment variables |
| ARG | Defines build-time variables |
| USER | Defines the execution user |
| LABEL | Adds image metadata |

### Sample Dockerfile

```dockerfile
FROM nginx:alpine

LABEL description="Day 31 Custom Nginx Website"

WORKDIR /usr/share/nginx/html

COPY website/ .

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Build a Custom Image

```bash
docker build -t day31-web:v1 .
```

### Verify the Image

```bash
docker images
docker history day31-web:v1
```

### Run the Container

```bash
docker run -d --name day31-web -p 8080:80 day31-web:v1
```

### Test the Application

```bash
curl http://localhost:8080
```

---

## 2. Docker Image Layers

Docker images are built using reusable filesystem layers.

### Benefits

- Faster image builds.
- Reduced storage consumption.
- Reusable layers.
- Build caching.

### Build Without Cache

```bash
docker build --no-cache -t day31-web:v1 .
```

### RUN vs CMD

| RUN | CMD |
|---|---|
| Executes during image build | Executes at container startup |
| Installs packages | Starts applications |
| Multiple instructions allowed | Only the last CMD takes effect |

---

## 3. Docker Volumes

Docker volumes provide persistent storage independent of the container lifecycle.

### Why Use Volumes?

- Persistent application data.
- Database storage.
- Container replacement.
- Data sharing.
- Backup and recovery.

### Docker Storage Types

| Storage Type | Description |
|---|---|
| Volume | Docker-managed persistent storage |
| Bind Mount | Maps a host file or directory |
| tmpfs | Temporary memory-backed storage |

### Create a Volume

```bash
docker volume create day31-data
```

### List Volumes

```bash
docker volume ls
```

### Inspect a Volume

```bash
docker volume inspect day31-data
```

### Mount a Volume

```bash
docker run -it --name volume-test \
  -v day31-data:/data alpine:3.20 sh
```

### Create Persistent Data

```bash
echo "Day 31 Docker Volume Practice" > /data/test.txt
cat /data/test.txt
exit
```

### Remove the Container

```bash
docker rm volume-test
```

### Verify Data Persistence

```bash
docker run --rm -v day31-data:/data \
  alpine:3.20 cat /data/test.txt
```

### Expected Output

```text
Day 31 Docker Volume Practice
```

### Key Learning

The data remains available even after removing the original container.

---

## 4. Docker Networking

Docker networking enables communication between containers, hosts and external services.

### Docker Network Types

| Network | Purpose |
|---|---|
| Bridge | Communication between containers on the same host |
| Host | Shares the host network namespace |
| None | Disables external networking |
| Overlay | Communication across multiple Docker hosts |

### List Networks

```bash
docker network ls
```

### Create a Custom Bridge Network

```bash
docker network create day31-network
```

### Inspect the Network

```bash
docker network inspect day31-network
```

### Run a Web Container

```bash
docker run -d --name web-server \
  --network day31-network nginx:alpine
```

### Run a Client Container

```bash
docker run -it --rm \
  --network day31-network alpine:3.20 sh
```

### Test Container Communication

```bash
wget -qO- http://web-server
```

### Key Learning

Containers connected to a user-defined bridge network can communicate using container names.

---

## 5. Docker Compose

Docker Compose is a tool used to define and manage multi-container applications using YAML.

### Benefits

- Simplifies application deployment.
- Manages multiple containers.
- Automates network creation.
- Manages persistent volumes.
- Supports repeatable deployments.

### Compose File

File name: `compose.yaml`

```yaml
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    image: day31-web:v1
    ports:
      - "8080:80"
    volumes:
      - website-data:/usr/share/nginx/html
    networks:
      - day31-network

  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    networks:
      - day31-network

volumes:
  website-data:
  redis-data:

networks:
  day31-network:
    driver: bridge
```

### Validate Compose Configuration

```bash
docker compose config
```

### Build and Start Services

```bash
docker compose up -d --build
```

### Verify Services

```bash
docker compose ps
```

### Test Website

```bash
curl http://localhost:8080
```

### Verify Redis

```bash
docker compose exec redis redis-cli ping
```

Expected output: `PONG`

### View Logs

```bash
docker compose logs
docker compose logs -f
docker compose logs web
```

### Stop and Start Services

```bash
docker compose stop
docker compose start
docker compose restart
```

### Remove Application

```bash
docker compose down
```

### Remove Application with Volumes

```bash
docker compose down -v
```

Warning: This permanently removes the project's non-external named volumes and their data.

---

## 6. Hands-on Practical Project

### Project Structure

```text
day31-docker/
├── Dockerfile
├── compose.yaml
└── website/
    └── index.html
```

### Application Components

- Nginx – Web server.
- Redis – In-memory data store.
- Dockerfile – Custom image creation.
- Volume – Persistent storage.
- Network – Container communication.
- Docker Compose – Application management.

### Practical Tasks

- [ ] Verify Docker and Compose installation.
- [ ] Create a custom Dockerfile.
- [ ] Build a custom Nginx image.
- [ ] Deploy a website.
- [ ] Create and inspect a Docker volume.
- [ ] Verify data persistence.
- [ ] Create a custom bridge network.
- [ ] Test container communication.
- [ ] Create a Compose YAML file.
- [ ] Deploy Nginx and Redis.
- [ ] Verify application logs.
- [ ] Stop and restart services.
- [ ] Clean up lab resources.

---

## 7. Docker Troubleshooting

### Container Not Starting

```bash
docker ps -a
docker logs container-name
docker inspect container-name
```

### Port Already in Use

```bash
docker ps
sudo ss -tulnp
```

### Network Communication Failure

```bash
docker network ls
docker network inspect day31-network
```

### Volume Troubleshooting

```bash
docker volume ls
docker volume inspect day31-data
```

### Docker Build Failure

- Verify Dockerfile syntax.
- Check the build context.
- Verify source files.
- Check base image availability.
- Review build logs.

---

## 8. Docker in the DevOps CI/CD Pipeline

Developer → GitHub → Jenkins → Docker Build → Container Registry → Deployment

Docker helps DevOps engineers automate application packaging, deployment and environment consistency.

---

## 9. Interview Questions and Answers

### Q1. What is a Dockerfile?

A Dockerfile is a text file containing instructions to build a custom Docker image.

### Q2. What is the difference between RUN and CMD?

RUN executes during image building, whereas CMD defines the default command at container startup.

### Q3. What is a Docker volume?

A Docker volume is Docker-managed persistent storage that exists independently of the container lifecycle.

### Q4. What is Docker Compose?

Docker Compose manages multi-container applications using a YAML configuration file.

### Q5. What is the difference between COPY and ADD?

Both copy files into an image, but ADD supports additional features such as extracting local tar archives.

### Q6. What is a custom bridge network?

It is a Docker network that allows containers on the same host to communicate using names.

### Q7. What is the difference between EXPOSE and -p?

EXPOSE documents a container port, while -p publishes the port on the host.

### Q8. What is the difference between docker compose stop and down?

Stop stops containers without removing them. Down removes containers and project networks by default.

### Q9. What is Docker image caching?

Docker reuses previously built layers when their inputs have not changed, reducing build time.

### Q10. What happens to named volumes after container removal?

Named volumes remain available unless explicitly removed.

---

## 10. Key Commands Revision

```bash
docker build -t image-name .
docker images
docker history image-name
docker ps -a
docker volume create volume-name
docker volume ls
docker volume inspect volume-name
docker network create network-name
docker network ls
docker network inspect network-name
docker compose config
docker compose up -d
docker compose ps
docker compose logs
docker compose stop
docker compose start
docker compose down
```

---

## 11. Key Takeaways

- Dockerfile automates custom image creation.
- Image layers improve build efficiency.
- Volumes provide persistent storage.
- Networks enable container communication.
- Docker Compose simplifies multi-container deployments.
- Docker is an important component of DevOps CI/CD pipelines.

---


## Conclusion

Today, I learned how to build custom Docker images, manage persistent storage, configure container networking and deploy multi-container applications using Docker Compose.

Continuing my hands-on journey towards becoming a skilled DevOps Engineer.

#DevOps #Docker #Dockerfile #DockerVolumes #DockerNetworking
#DockerCompose #Linux #Nginx #Redis #CICD #77DayDevOpsChallenge
