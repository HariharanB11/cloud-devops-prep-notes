# DOCKER & CONTAINERIZATION – INTERVIEW NOTES

## 1. CONTAINER FUNDAMENTALS

### What is Docker?

Docker is a containerization platform used to package an application and its dependencies into a lightweight, portable unit called a container.

**Why companies use Docker:**
- Consistent environments across development, testing and production.
- Faster deployment and scaling.
- Application isolation.
- Better resource utilization than traditional VMs.
- Easy CI/CD integration.
- Portability across different environments.

### VM vs Container

| Virtual Machine | Container |
|---|---|
| Runs a complete guest OS | Shares host OS kernel |
| Uses a hypervisor | Uses container runtime |
| Heavy resource usage | Lightweight |
| Slower startup | Faster startup |
| Strong OS-level isolation | Process-level isolation |

### Docker Architecture

Docker follows a client-server architecture.

- **Docker CLI:** Accepts commands such as `docker run`.
- **Docker daemon (`dockerd`):** Manages images, containers, networks and volumes.
- **Docker Engine:** Docker platform that includes the API, daemon and CLI.
- **Container runtime:** Runs containers. Common components include containerd and runc.
- **Docker Registry:** Stores images (Docker Hub, Amazon ECR).

### Image vs Container

| Image | Container |
|---|---|
| Read-only template | Running or stopped instance |
| Used to create containers | Created from an image |
| Stored in layers | Has a writable container layer |
| Example: nginx:latest | Example: nginx-container |

### Namespaces and cgroups

- **Namespaces:** Isolate processes, networking, mounts, users and other resources.
- **cgroups:** Control and limit CPU, memory and other resource usage.

### Container Lifecycle

`Created → Running → Paused → Stopped → Removed`

### Interviewer:

> What happens when you execute `docker run nginx`?

### Answer

1. Docker checks whether the image exists locally.
2. If missing, it pulls the image from a registry.
3. Docker creates a container.
4. The runtime starts the container process.
5. Nginx runs inside the container.

---

## 2. IMPORTANT DOCKER COMMANDS

### Image commands

```bash
docker pull nginx
docker images
docker image ls
docker build -t myapp:v1 .
docker tag myapp:v1 username/myapp:v1
docker push username/myapp:v1
docker rmi nginx
```

### Container commands

```bash
docker run -d --name web -p 8080:80 nginx
docker ps
docker ps -a
docker start web
docker stop web
docker restart web
docker rm web
docker rm -f web
```

### Execute and inspect

```bash
docker exec -it web bash
docker exec -it web sh
docker attach web
docker logs web
docker logs -f web
docker logs --tail 100 web
docker inspect web
docker stats
docker top web
docker port web
```

- `exec`: Starts a new process inside a running container.
- `attach`: Attaches to the container's main process.
- `logs`: Displays container stdout/stderr.
- `inspect`: Shows detailed container configuration.
- `stats`: Displays CPU and memory usage.
- `top`: Displays processes inside a container.

### Volume commands

```bash
docker volume ls
docker volume create app-data
docker volume inspect app-data
docker volume rm app-data
```

### Network commands

```bash
docker network ls
docker network create app-net
docker network inspect app-net
docker network connect app-net web
docker network disconnect app-net web
docker network rm app-net
```

### System and cleanup commands

```bash
docker info
docker version
docker system df
docker system prune
docker system prune -a
docker volume prune
docker image prune
```

**Important:** `docker system prune -a` removes unused images as well as stopped containers and unused networks. Volume cleanup is separate unless explicitly requested. Review resources before deleting anything.

---

## 3. DOCKERFILE – HOW TO WRITE A DOCKERFILE

### What is a Dockerfile?

A Dockerfile is a text file containing instructions to build a Docker image.

**Basic Dockerfile syntax:**

```dockerfile
FROM nginx:alpine

WORKDIR /app

COPY . .

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Important Dockerfile instructions

| Instruction | Purpose |
|---|---|
| FROM | Selects the base image |
| RUN | Executes commands during image build |
| CMD | Default command when container starts |
| ENTRYPOINT | Main executable for the container |
| COPY | Copies files into the image |
| ADD | Copies files and can extract local archives |
| WORKDIR | Sets working directory |
| ENV | Defines environment variables |
| ARG | Defines build-time variables |
| EXPOSE | Documents the application port |
| USER | Sets the runtime user |
| HEALTHCHECK | Defines container health checks |

### RUN vs CMD vs ENTRYPOINT

- `RUN`: Executes during image build.
- `CMD`: Provides the default runtime command or arguments.
- `ENTRYPOINT`: Defines the main executable.

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y nginx

CMD ["nginx", "-g", "daemon off;"]
```

### Shell form vs Exec form

```dockerfile
# Shell form
CMD nginx -g "daemon off;"

# Exec form – preferred
CMD ["nginx", "-g", "daemon off;"]
```

Exec form avoids an extra shell process and generally handles signals more reliably.

### ARG vs ENV

```dockerfile
ARG APP_VERSION=1.0
ENV APP_ENV=production
```

- `ARG`: Available during image build.
- `ENV`: Available in the image and container runtime environment.

Do not store passwords or secrets in ARG or ENV.

### HEALTHCHECK

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

### Layer caching

Docker builds images in layers. Unchanged layers can be reused to speed up builds.

**Best practice:** Copy dependency files and install dependencies before copying frequently changed application source code.

### .dockerignore

Prevents unnecessary files from entering the build context.

```text
.git
node_modules
.env
*.log
__pycache__
```

### Multi-stage build

Used to reduce final image size by separating build dependencies from runtime dependencies.

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### How to build and run

```bash
docker build -t myapp:v1 .
docker run -d --name myapp -p 8080:80 myapp:v1
docker ps
```

### Interviewer:

> How do you reduce Docker image size?

### Answer

1. Use lightweight base images.
2. Use multi-stage builds.
3. Remove unnecessary packages and files.
4. Use `.dockerignore`.
5. Combine related RUN commands where appropriate.
6. Avoid copying unnecessary dependencies.
7. Use specific image tags instead of blindly using `latest`.

---

## 4. DOCKER NETWORKING

### Docker network types

| Network | Purpose |
|---|---|
| Bridge | Default network for standalone containers |
| Host | Shares host network namespace |
| None | Disables normal container networking |
| Overlay | Connects containers across Docker hosts, commonly with Swarm |

### Create a bridge network

```bash
docker network create app-net

docker run -d \
  --name web \
  --network app-net \
  nginx

docker run -d \
  --name app \
  --network app-net \
  myapp:v1
```

Containers on the same user-defined bridge network can communicate using container names.

### Port mapping

```bash
docker run -d -p 8080:80 nginx
```

- Host port: `8080`
- Container port: `80`
- Access: `http://localhost:8080`

### Host networking

```bash
docker run --network host nginx
```

Container shares the host network namespace. Port publishing is not needed and is ignored in this mode.

### Container DNS

Docker provides DNS-based service discovery on user-defined networks. Containers can communicate using container or service names.

### Interviewer:

> Two containers are running, but one cannot communicate with the other. What will you check?

### Answer

1. Check whether both containers are running.
2. Check their network attachments.
3. Verify they are on the same user-defined network.
4. Test DNS using `getent hosts container-name`.
5. Check the destination application's listening port.
6. Check firewall rules and application configuration.

Commands:

```bash
docker ps
docker network ls
docker network inspect app-net
docker exec -it app sh
```

---

## 5. DOCKER STORAGE

### Why is Docker storage required?

Containers are generally ephemeral. Data in their writable layer can be lost when containers are removed.

Docker provides persistent storage through volumes and bind mounts.

### Types of storage

| Type | Purpose |
|---|---|
| Volume | Managed by Docker; preferred for persistent application data |
| Bind mount | Maps a host directory/file into a container |
| tmpfs | Stores temporary data in host memory |

### Docker volume example

```bash
docker volume create app-data

docker run -d \
  --name db \
  -v app-data:/var/lib/mysql \
  mysql:8
```

### Bind mount example

```bash
docker run -d \
  --name web \
  -v /host/app:/usr/share/nginx/html \
  nginx
```

### tmpfs example

```bash
docker run -d \
  --tmpfs /app/cache \
  nginx
```

### Volume backup

```bash
docker run --rm \
  -v app-data:/data \
  -v "$PWD":/backup \
  alpine \
  tar czf /backup/app-data.tar.gz -C /data .
```

### Volume restore

Create an empty volume and extract the backup into it:

```bash
docker volume create restored-data

docker run --rm \
  -v restored-data:/data \
  -v "$PWD":/backup \
  alpine \
  tar xzf /backup/app-data.tar.gz -C /data
```

**Important:** For databases, use application-consistent backups where possible. A filesystem archive of a live database volume is not automatically a reliable database backup.

---

## 6. DOCKER COMPOSE

### What is Docker Compose?

Docker Compose is used to define and manage multi-container applications using a YAML file, usually named `compose.yaml` or `docker-compose.yml`.

Example use case:
- Frontend container.
- Backend container.
- MySQL database container.

### Basic Compose YAML

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    restart: unless-stopped

  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      APP_ENV: production
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8
    environment:
      MYSQL_DATABASE: appdb
      MYSQL_USER: appuser
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - db-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

**Important:** Keep database passwords in an untracked `.env` file or a proper secrets manager. The example uses variable substitution; production deployments should consider Compose secrets or an external secrets manager.

### Important Compose commands

```bash
docker compose up
docker compose up -d
docker compose down
docker compose down -v
docker compose ps
docker compose logs
docker compose logs -f app
docker compose exec app sh
docker compose build
docker compose pull
docker compose restart
docker compose config
```

- `up -d`: Starts services in the background.
- `down`: Stops and removes project containers and networks.
- `down -v`: Also removes declared named and attached anonymous volumes.
- `exec`: Runs a command inside a running service container.
- `config`: Validates and renders the Compose configuration.

### Important Compose concepts

- **Services:** Application components.
- **Networks:** Service communication.
- **Volumes:** Persistent data.
- **Environment:** Runtime configuration.
- **Healthcheck:** Checks service health.
- **depends_on:** Controls startup dependency ordering; health-based conditions can wait for a dependency's health.
- **Restart policies:** `no`, `always`, `on-failure`, `unless-stopped`.
- **Profiles:** Enable optional services only when requested.

### Interviewer:

> Your application depends on MySQL, but the application starts before the database is ready. How do you fix it?

### Answer

1. Add a MySQL health check.
2. Use `depends_on` with `condition: service_healthy`.
3. Configure the application to retry database connections.
4. Verify database credentials and network connectivity.

**Remember:** `depends_on` without a health condition does not guarantee the database is ready to accept connections.

---

## 7. DOCKER SECURITY

### Important Docker security practices

1. Run containers as non-root users.
2. Use trusted and minimal base images.
3. Scan images for vulnerabilities using Trivy or Docker Scout.
4. Never hardcode passwords or API keys in Dockerfiles.
5. Use secrets management.
6. Use read-only filesystems wherever possible.
7. Drop unnecessary Linux capabilities.
8. Apply CPU and memory limits.
9. Keep Docker Engine updated.
10. Restrict access to the Docker daemon/socket.
11. Use image signing and provenance verification.

### Non-root container example

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

### Run with security restrictions

```bash
docker run -d \
  --name secure-app \
  --read-only \
  --cap-drop=ALL \
  --memory=512m \
  --cpus=1 \
  nginx:alpine
```

Some applications need writable temporary directories or specific capabilities. Test restrictions before production deployment.

### Image scanning

```bash
trivy image nginx:alpine
```

### Docker daemon security

- Restrict access to `/var/run/docker.sock`.
- Do not expose the Docker API publicly without strong authentication and TLS.
- Give access only to trusted administrators and automation.
- Remember that Docker socket access is effectively highly privileged on the host.

---

## 8. DOCKER TROUBLESHOOTING – REAL-TIME SCENARIOS

### SCENARIO 1: Container exits immediately

**Interviewer:**

> Your Docker container starts and immediately exits. How will you troubleshoot?

**Answer:**

1. Check container status.
2. Check application logs.
3. Check the Dockerfile CMD and ENTRYPOINT.
4. Verify the application runs in the foreground.
5. Check configuration and missing dependencies.

```bash
docker ps -a
docker logs container-name
docker inspect container-name
```

**Root cause:** The main application process completed or crashed.

**Prevention:** Use the correct startup command and validate the application before deployment.

### SCENARIO 2: Container is continuously restarting

**Interviewer:**

> A container is stuck in a restart loop. What will you do?

**Answer:**

1. Check restart count and status.
2. Read container logs.
3. Inspect environment variables and configuration.
4. Check dependency availability.
5. Check memory limits and exit codes.

```bash
docker ps -a
docker logs --tail 100 container-name
docker inspect container-name
```

### SCENARIO 3: Application is not accessible

**Interviewer:**

> Container is running, but the application is not accessible from the browser. What will you check?

**Answer:**

1. Verify container status.
2. Verify host-to-container port mapping.
3. Check whether the application listens on `0.0.0.0`, not only `127.0.0.1`.
4. Check application logs.
5. Verify firewall and security group rules.

```bash
docker ps
docker port container-name
docker logs container-name
docker inspect container-name
```

### SCENARIO 4: Port binding conflict

**Interviewer:**

> Docker says the port is already allocated. How will you resolve it?

**Answer:**

1. Identify the process or container using the port.
2. Check existing Docker containers.
3. Stop the conflicting service if appropriate or select another host port.

```bash
docker ps
sudo ss -tulnp | grep :8080
docker stop old-container
docker run -d -p 8081:80 nginx
```

### SCENARIO 5: Containers cannot communicate

**Interviewer:**

> Backend cannot connect to the database container. What will you check?

**Answer:**

1. Check both container statuses.
2. Confirm both are on the same user-defined network.
3. Check database hostname and port.
4. Verify database is ready and listening.
5. Check credentials and application configuration.

```bash
docker network inspect app-net
docker exec -it backend sh
getent hosts db
```

### SCENARIO 6: Docker image build fails

**Interviewer:**

> Docker image build is failing. How will you troubleshoot?

**Answer:**

1. Read the exact failing build step.
2. Check Dockerfile syntax.
3. Verify base image availability.
4. Check package repositories and network connectivity.
5. Verify COPY source paths and build context.
6. Rebuild with detailed output.

```bash
docker build --no-cache --progress=plain -t myapp:v1 .
```

### SCENARIO 7: Disk space consumed by Docker

**Interviewer:**

> Server disk usage is high because of Docker images and containers. What will you do?

**Answer:**

1. Check filesystem usage.
2. Check Docker disk usage.
3. Identify unused images, stopped containers and build cache.
4. Clean only resources that are safe to remove.

```bash
df -h
docker system df
docker ps -a
docker images
docker system prune
docker builder prune
```

**Important:** Do not blindly remove volumes because they may contain production data.

### SCENARIO 8: Volume permission issue

**Interviewer:**

> Application cannot write to a mounted volume. How will you fix it?

**Answer:**

1. Check container user and UID/GID.
2. Check host directory ownership and permissions.
3. Verify mount path.
4. Correct permissions or ownership safely.

```bash
docker inspect container-name
docker exec -it container-name id
ls -ld /host/app
```

### SCENARIO 9: Container memory limit exceeded

**Interviewer:**

> Your container gets killed due to memory usage. What will you check?

**Answer:**

1. Check container memory usage.
2. Inspect configured memory limit.
3. Check application memory leaks.
4. Review logs and host kernel OOM messages.
5. Optimize application or adjust limits based on available host capacity.

```bash
docker stats
docker inspect container-name
free -h
dmesg -T | grep -i oom
```

### SCENARIO 10: Health check failing

**Interviewer:**

> Docker shows a container as unhealthy. What will you do?

**Answer:**

1. Inspect health-check configuration.
2. Check health-check logs.
3. Verify the endpoint or command works inside the container.
4. Check startup time and timeout/retry settings.
5. Verify application dependencies.

```bash
docker inspect container-name
docker logs container-name
docker exec -it container-name sh
```

### SCENARIO 11: Docker daemon unavailable

**Interviewer:**

> Docker commands return an error saying they cannot connect to the Docker daemon. How will you troubleshoot?

**Answer:**

1. Check Docker service status.
2. Check daemon logs.
3. Verify socket permissions.
4. Check disk space and daemon configuration.
5. Restart the daemon only after understanding the impact on running workloads.

```bash
sudo systemctl status docker
sudo journalctl -u docker -n 100
sudo systemctl restart docker
docker info
```

---

## 9. DOCKER IN CI/CD PIPELINE

### Interviewer:

> How do you integrate Docker into a CI/CD pipeline?

### Answer

1. Developer pushes code to Git.
2. CI pipeline checks out the code.
3. Runs tests and code quality checks.
4. Builds Docker image.
5. Scans the image.
6. Tags the image with a unique version.
7. Pushes the image to a registry such as Amazon ECR.
8. Deploys the image to the target environment.
9. Verifies application health.

### Example commands

```bash
docker build -t myapp:$BUILD_NUMBER .

docker tag myapp:$BUILD_NUMBER \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp:$BUILD_NUMBER

docker push \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp:$BUILD_NUMBER
```

**Best practices:**
- Use immutable tags such as build numbers or Git commit SHAs.
- Avoid deploying `latest` blindly.
- Scan images before deployment.
- Use IAM roles or short-lived credentials for registry authentication.
- Keep secrets out of pipeline logs.
- Verify deployment health and maintain a rollback strategy.

---

## 10. PRACTICAL DOCKER PROJECTS

### Project 1: Dockerize a web application

- Create a simple Node.js or Python application.
- Write a Dockerfile.
- Build an image.
- Run it with port mapping.
- Check logs and container health.

### Project 2: Multi-container application

- Create frontend, backend and database services.
- Write a Compose YAML file.
- Configure networks and volumes.
- Add health checks.
- Test service-to-service communication.

### Project 3: Docker CI/CD pipeline

- Push application code to GitHub.
- Build the Docker image through Jenkins or GitHub Actions.
- Scan the image with Trivy.
- Push to Amazon ECR.
- Deploy to an EC2 instance.

### Project 4: Docker troubleshooting lab

- Intentionally break port mapping.
- Stop the database.
- Introduce a wrong volume permission.
- Set a low memory limit.
- Fill a test filesystem with unused images.
- Diagnose each issue using logs, inspect, stats and system commands.

---

## 11. DOCKER BEST PRACTICES – QUICK REVISION

- Use lightweight and trusted base images.
- Use multi-stage builds.
- Keep Dockerfiles simple.
- Use `.dockerignore`.
- Run containers as non-root.
- Use volumes for persistent data.
- Use user-defined bridge networks.
- Configure health checks.
- Apply CPU and memory limits.
- Scan images for vulnerabilities.
- Use immutable image tags.
- Never store secrets inside images.
- Monitor container logs and resource usage.
- Clean unused resources carefully.
- Keep Docker Engine and images updated.

---

## 12. IMPORTANT INTERVIEW DIFFERENCES

| Topic | Difference |
|---|---|
| Image vs Container | Template vs running/stopped instance |
| RUN vs CMD | Build-time vs runtime default |
| CMD vs ENTRYPOINT | Default command/arguments vs main executable |
| COPY vs ADD | Copy files vs copy plus additional archive/URL features |
| ARG vs ENV | Build-time variable vs environment variable |
| Volume vs Bind mount | Docker-managed storage vs host path mapping |
| EXPOSE vs -p | Documents container port vs publishes host port |
| Docker stop vs kill | Graceful stop vs immediate termination |
| Docker exec vs attach | Starts a new process vs attaches to main process |
| Docker Compose vs Dockerfile | Multi-container configuration vs image build instructions |
| Bridge vs Host | Isolated Docker network vs shared host network |

---

## 13. DOCKER INTERVIEW CHECKLIST

- [ ] Explain Docker architecture.
- [ ] Explain VM vs containers.
- [ ] Understand images and containers.
- [ ] Practice all important Docker commands.
- [ ] Write Dockerfiles from scratch.
- [ ] Understand Dockerfile instructions.
- [ ] Build multi-stage Docker images.
- [ ] Understand Docker networking.
- [ ] Create volumes and bind mounts.
- [ ] Write Docker Compose YAML.
- [ ] Configure health checks and restart policies.
- [ ] Understand Docker security.
- [ ] Troubleshoot real-world container failures.
- [ ] Integrate Docker with Jenkins/GitHub Actions.
- [ ] Build and push images to Amazon ECR.

**INTERVIEW TIP:** For every production troubleshooting question, follow this order:

1. Identify the issue.
2. Check status and logs.
3. Inspect configuration.
4. Identify the root cause.
5. Apply the fix.
6. Verify application health.
7. Explain prevention and monitoring.

**Remember:** Docker interviews are not just about memorizing commands. Be ready to write a Dockerfile, explain a Compose file, build an image, run containers, configure networking and storage, and troubleshoot a failing application.