# Docker Commands — Zero to Hero 🐳

A practical, copy‑pastable cheat sheet of Docker and Docker Compose commands with inline comments. Safe to push into your repo.

> Tip: Lines starting with `#` are comments. They work in Linux/macOS shells and PowerShell.

---

## 0) Version & Help

```bash
docker --version        # Show Docker CLI version
docker version          # Client + server (daemon) versions
docker info             # Detailed info about Docker engine and system
docker help             # Top‑level help
docker <command> --help # Help for a specific command, e.g., docker run --help
```
```bash
docker compose version  # Compose plugin version (v2+)
```

---

## 1) Images 🖼️

```bash
docker pull <image>[:tag]                # Pull an image (latest tag by default)
docker images [-a]                       # List images (-a shows intermediate)
docker rmi <image|id>...                 # Remove image(s)
docker rmi -f <image>                    # Force remove an image in use
docker tag <src-image[:tag]> <repo[:tag]># Add a new tag to an image
docker save -o image.tar <image[:tag]>   # Save image to tar (portable)
docker load -i image.tar                 # Load image from tar
docker history <image>                   # Show image layer history
docker inspect <image|id>                # Low-level JSON info about image
```

**Build images**

```bash
docker build -t <name:tag> .             # Build from Dockerfile in current dir
docker build -f ./path/Dockerfile -t app:dev .  # Build with explicit Dockerfile
docker buildx ls                         # List builders (advanced multi-arch)
docker buildx create --use               # Create & set current builder
docker buildx build -t <name:tag> .      # Build with BuildKit
docker buildx build --platform linux/amd64,linux/arm64 -t app:multi .
docker buildx bake                       # Build via bake file (docker-bake.hcl)
```

---

## 2) Containers 📦

**Create & run**

```bash
docker run hello-world                                  # Quick test
docker run -it --rm alpine sh                           # Interactive shell
docker run -d --name web -p 8080:80 nginx               # Detached NGINX
docker run -d --name app --restart unless-stopped app:1 # Auto-restart policy
docker run -e KEY=VALUE image:tag                       # Set env var(s)
docker run --env-file .env image:tag                    # Load env from file
docker run -v host_dir:/container_dir image:tag         # Bind mount
docker run -v namedvol:/data image:tag                  # Named volume
docker run --mount type=bind,src="$(pwd)"/src,dst=/app/src image:tag
docker run --network mynet image:tag                    # Attach to network
docker run --cpus=1.5 --memory=512m image:tag           # Resource limits
docker run --name db -e POSTGRES_PASSWORD=pass -p 5432:5432 postgres:15
```

**Lifecycle**

```bash
docker ps                         # List running containers
docker ps -a                      # List all (including exited)
docker start <name|id>            # Start existing container
docker stop <name|id>             # Graceful stop
docker restart <name|id>          # Restart
docker kill <name|id>             # Force stop (SIGKILL)
docker rm <name|id>               # Remove stopped container
docker rm -f <name|id>            # Stop & remove forcefully
docker rename <old> <new>         # Rename a container
docker update --restart=always <name|id> # Change restart policy
docker wait <name|id>             # Block until container exits (returns code)
```

**Interact**

```bash
docker logs <name|id>                         # Show logs
docker logs -f --tail 100 <name|id>           # Follow last 100 lines
docker exec -it <name|id> sh                  # Open interactive shell (sh)
docker exec -it <name|id> /bin/bash           # ...or bash if available
docker cp <name|id>:/path/in/container ./     # Copy from container
docker cp ./localfile <name|id>:/app/file     # Copy to container
docker top <name|id>                          # Show running processes
docker inspect <name|id>                      # Low-level JSON info
docker attach <name|id>                       # Attach to STDIN/STDOUT
docker pause <name|id>                        # Pause processes
docker unpause <name|id>                      # Unpause
```

**Create from a stopped container**

```bash
docker commit <container> <newimage:tag> # Snapshot container as image
```

---

## 3) Networks 🌐

```bash
docker network ls                                   # List networks
docker network create mynet                         # Create user-defined bridge
docker network create -d overlay myoverlay          # Swarm/overlay network
docker network inspect mynet                        # Inspect network
docker network connect mynet <container>            # Attach container
docker network disconnect mynet <container>         # Detach container
docker network rm <network>                         # Remove network
```

---

## 4) Volumes 💾

```bash
docker volume ls                         # List volumes
docker volume create mydata              # Create named volume
docker volume inspect mydata             # Inspect volume
docker volume rm mydata                  # Remove volume
docker run -v mydata:/var/lib/postgresql/data postgres:15  # Use volume
```

---

## 5) System Cleanup 🧹

```bash
docker system df                        # Disk usage
docker system prune -f                  # Remove unused containers/networks/images
docker system prune -a -f               # Also remove all unused images
docker system prune -a --volumes -f     # Also remove volumes (DATA LOSS)
docker image prune -a -f                # Prune dangling + unused images
docker container prune -f               # Prune stopped containers
docker volume prune -f                  # Prune unused volumes
docker network prune -f                 # Prune unused networks
```

---

## 6) Registry & Repos (Docker Hub, GHCR, ECR) 📤📥

```bash
docker login                            # Login to registry (prompts for creds)
docker logout                           # Logout
docker tag app:latest myuser/app:1.0.0  # Tag image for your registry/repo
docker push myuser/app:1.0.0            # Push to registry
docker pull myuser/app:1.0.0            # Pull from registry
```

**Private registries (examples)**

```bash
# GitHub Container Registry (GHCR)
docker login ghcr.io                   # Use a PAT with packages:write
docker tag app ghcr.io/<org>/<repo>/app:1.0.0
docker push ghcr.io/<org>/<repo>/app:1.0.0
```

---

## 7) Inspecting & Troubleshooting 🔎

```bash
docker events                          # Real-time events from the daemon
docker stats                           # Live container resource usage
docker inspect <obj>                   # JSON inspect (image/container/volume/net)
docker inspect -f '{{.State.Health.Status}}' <name>  # Healthcheck status
docker logs <name>                     # Container logs
docker logs -f <name>                  # Follow logs
```

**Filtering & formatting**

```bash
docker ps --filter "status=exited"             # Filter by status
docker images --filter "dangling=true"         # Show dangling images
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"  # Pretty table
```

---

## 8) Compose (v2: `docker compose`) 🧰

**Core lifecycle**

```bash
docker compose up                             # Create & start all services
docker compose up -d                          # Detached
docker compose up --build                     # Build images before starting
docker compose build                          # Build only
docker compose build --no-cache               # Rebuild from scratch
docker compose down                           # Stop & remove containers/networks
docker compose down -v                        # Also remove named volumes (DATA)
docker compose pull                           # Pull service images
docker compose push                           # Push built images (if tagged)
docker compose restart                        # Restart services
docker compose stop                           # Stop without removing
docker compose start                          # Start stopped services
```

**Targeting services**

```bash
docker compose up -d api db                   # Start only api + db
docker compose logs -f api                    # Follow logs for api
docker compose exec api sh                    # Exec into container (api)
docker compose run --rm worker bash           # Run a one-off command
```

**Multiple files / envs**

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
docker compose --env-file .env.production up -d
```

**Introspection**

```bash
docker compose ps                              # Show service status
docker compose config                          # Validate & view merged config
docker compose images                          # List images used by services
docker compose ls                              # List compose projects
```

---

## 9) Contexts (Switching Engines/Hosts) 🖧

```bash
docker context ls                        # List contexts
docker context use default               # Switch to a context
docker context create myctx --docker "host=ssh://user@host"  # Remote host
docker -c myctx ps                       # Run a command against a context
# Docker Desktop (Windows) engine switch (via CLI helper)
# "DockerCli.exe" -SwitchLinuxEngine | -SwitchWindowsEngine
```

---

## 10) Dockerfile Essentials 🧱

```Dockerfile
# syntax=docker/dockerfile:1.7
FROM node:20-alpine            # Base image
WORKDIR /app                   # Set working directory
COPY package*.json ./          # Copy dependency manifests
RUN npm ci --only=prod         # Install deps
COPY . .                       # Copy the rest of the source
EXPOSE 3000                    # Document container port
HEALTHCHECK --interval=30s --timeout=5s \
  CMD node healthcheck.js || exit 1  # Optional healthcheck
CMD ["node", "server.js"]      # Default command
```

---

## 11) Swarm (optional) 🐝

```bash
docker swarm init                          # Initialize swarm
docker node ls                             # List swarm nodes
docker service create --name web -p 80:80 nginx   # Create a service
docker service ls                          # List services
docker service scale web=3                 # Scale service
docker service ps web                      # Tasks for a service
docker stack deploy -c docker-compose.yml mystack  # Deploy a stack
docker stack ls                            # List stacks
docker stack rm mystack                    # Remove a stack
```

---

## 12) Quick “Reset” Snippets ⚠️

```bash
# Stop all running containers
docker ps -q | xargs -r docker stop

# Remove all containers (stopped)
docker ps -aq | xargs -r docker rm -f

# Remove ALL images
docker images -q | xargs -r docker rmi -f

# Prune everything including volumes (DATA LOSS)
docker system prune -a --volumes -f
```

> **Windows PowerShell equivalents**
```powershell
docker ps -aq | ForEach-Object { docker stop $_ }
docker ps -aq | ForEach-Object { docker rm -f $_ }
docker images -q | ForEach-Object { docker rmi -f $_ }
docker system prune -a --volumes -f
```

---

## 13) Useful One‑liners 🧪

```bash
# Tail logs from all running containers
docker ps -q | xargs -r -I{} sh -c 'echo "=== {} ==="; docker logs --tail 50 -f {}'

# See container IPs on a network
docker network inspect bridge -f '{{range .Containers}}{{.Name}} -> {{.IPv4Address}}{{"\n"}}{{end}}'
```

---

## 14) Common Gotchas ❗

- **“Cannot connect to the Docker daemon”** → start/restart Docker Desktop; verify `docker info`.
- **File permissions with bind mounts** → set proper `uid/gid` or use named volumes.
- **Ports already in use** → change host mapping (`-p 8081:80`) or free the port.
- **WSL2 on Windows** → `wsl --status`, `wsl --shutdown`, restart Docker Desktop if needed.
- **Multi‑arch builds** → use `buildx` and `--platform` flags.

---

Happy shipping! 🚢
