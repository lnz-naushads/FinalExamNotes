╔════════════════════════════════════════════════════════════════════╗
║  DOCKER & PODMAN CHEAT SHEET                                       ║
║  mylinux.work                                                      ║
╚════════════════════════════════════════════════════════════════════╝

## Overview

Docker and Podman command reference for daily container work. Commands are identical unless noted — replace `docker` with `podman` as needed.

---

## Container Lifecycle

### Run

```bash
# run interactively
docker run -it ubuntu:22.04 bash

# run detached
docker run -d --name myapp -p 8080:80 nginx:alpine

# run and auto-remove on exit
docker run --rm -it alpine sh

# run with environment variables
docker run -d --name app \
  -e DB_HOST=db.local \
  -e DB_PASS=secret \
  --env-file .env \
  myapp:latest

# run with resource limits
docker run -d --name app \
  --memory 512m \
  --cpus 1.5 \
  --restart unless-stopped \
  myapp:latest

# run with volume and network
docker run -d --name app \
  -v /host/data:/app/data \
  -v app-config:/etc/app \
  --network backend \
  -p 8080:80 \
  myapp:latest
```

### Manage

```bash
docker start myapp
docker stop myapp
docker restart myapp
docker pause myapp
docker unpause myapp

# stop with timeout
docker stop -t 30 myapp

# force kill
docker kill myapp

# remove container
docker rm myapp
docker rm -f myapp            # force (even if running)

# remove all stopped containers
docker container prune -f
```

### Exec & Attach

```bash
# exec into running container
docker exec -it myapp bash
docker exec -it myapp sh

# exec as root (even if container runs as non-root)
docker exec -u root -it myapp bash

# exec a single command
docker exec myapp cat /etc/hostname

# attach to container's main process
docker attach myapp            # Ctrl+P, Ctrl+Q to detach
```

### Logs & Inspect

```bash
# follow logs
docker logs -f myapp

# last 100 lines
docker logs --tail 100 myapp

# with timestamps
docker logs -t myapp

# since timestamp
docker logs --since 2026-03-30T10:00:00 myapp

# inspect container config
docker inspect myapp
docker inspect --format '{{.NetworkSettings.IPAddress}}' myapp

# running processes
docker top myapp

# live resource stats
docker stats
docker stats myapp --no-stream
```

### Copy

```bash
# copy from container
docker cp myapp:/app/config.yaml ./config.yaml

# copy to container
docker cp ./config.yaml myapp:/app/config.yaml
```

---

## Image Management

```bash
# pull image
docker pull nginx:alpine
docker pull registry.example.com/myapp:v1.2

# list images
docker images
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# build image
docker build -t myapp:latest .
docker build -t myapp:v1.2 -f Dockerfile.prod .

# multi-stage build (no cache)
docker build --no-cache -t myapp:latest .

# tag image
docker tag myapp:latest registry.example.com/myapp:v1.2

# push to registry
docker push registry.example.com/myapp:v1.2

# remove image
docker rmi myapp:latest
docker rmi -f myapp:latest

# remove dangling images
docker image prune -f

# remove ALL unused images
docker image prune -a -f

# image history (layers)
docker history myapp:latest

# save / load (offline transfer)
docker save myapp:latest | gzip > myapp.tar.gz
docker load < myapp.tar.gz

# export / import (container filesystem)
docker export myapp > myapp-fs.tar
docker import myapp-fs.tar myapp:imported
```

---

## Volumes

```bash
# create named volume
docker volume create app-data

# list volumes
docker volume ls

# inspect volume
docker volume inspect app-data

# remove volume
docker volume rm app-data

# remove all unused volumes
docker volume prune -f

# mount types
docker run -d \
  -v app-data:/app/data \                    # named volume
  -v /host/path:/container/path \            # bind mount
  -v /host/path:/container/path:ro \         # read-only bind mount
  --mount type=tmpfs,destination=/tmp \      # tmpfs
  myapp:latest
```

**Podman difference:** Podman volumes default to `:Z` (SELinux relabel). On SELinux-enabled systems:

```bash
# podman with SELinux labels
podman run -v /data:/data:Z myapp          # private label
podman run -v /data:/data:z myapp          # shared label
```

---

## Networks

```bash
# create network
docker network create backend
docker network create --driver bridge --subnet 172.20.0.0/16 backend

# list networks
docker network ls

# inspect network
docker network inspect backend

# connect / disconnect container
docker network connect backend myapp
docker network disconnect backend myapp

# remove network
docker network rm backend

# remove unused networks
docker network prune -f

# run container on specific network with alias
docker run -d --name myapp --network backend --network-alias app myapp:latest
```

---

## Compose Commands

Works with `docker compose` (v2 plugin) or `docker-compose` (standalone). Podman uses `podman-compose` or `podman compose`.

```bash
# start all services (detached)
docker compose up -d

# start specific service
docker compose up -d nginx

# stop and remove
docker compose down

# stop and remove including volumes
docker compose down -v

# list running services
docker compose ps

# follow logs
docker compose logs -f
docker compose logs -f nginx

# build images
docker compose build
docker compose build --no-cache

# pull images
docker compose pull

# exec into service
docker compose exec app bash

# restart service
docker compose restart nginx

# scale service
docker compose up -d --scale worker=3

# show config (validates compose file)
docker compose config

# run one-off command
docker compose run --rm app python manage.py migrate
```

---

## Useful Flags Reference

| Flag | Description |
|------|-------------|
| `-d` | Detached (background) |
| `--rm` | Remove container on exit |
| `-v host:container` | Volume mount |
| `-p host:container` | Port mapping |
| `--name` | Container name |
| `--restart` | Restart policy: `no`, `always`, `unless-stopped`, `on-failure:N` |
| `--network` | Attach to network |
| `-e KEY=VAL` | Environment variable |
| `--env-file` | Environment file |
| `--memory` / `-m` | Memory limit (e.g., `512m`, `2g`) |
| `--cpus` | CPU limit (e.g., `1.5`) |
| `--user` / `-u` | Run as user (e.g., `1000:1000`) |
| `--read-only` | Read-only root filesystem |
| `--cap-drop ALL` | Drop all capabilities |
| `--cap-add` | Add specific capability |
| `--security-opt` | Security options (e.g., `no-new-privileges`) |
| `--pid host` | Share host PID namespace |
| `--log-driver` | Logging driver (e.g., `json-file`, `journald`) |

---

## Dockerfile Directives

```dockerfile
FROM ubuntu:22.04 AS builder
LABEL maintainer="ops@example.com"
ARG APP_VERSION=1.0.0
ENV APP_ENV=production

WORKDIR /app
COPY requirements.txt .
RUN apt-get update && apt-get install -y --no-install-recommends \
      python3 python3-pip \
    && pip3 install -r requirements.txt \
    && apt-get purge -y --auto-remove python3-pip \
    && rm -rf /var/lib/apt/lists/*

COPY . .

# multi-stage: final image
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app /app
WORKDIR /app

EXPOSE 8080
USER 1000:1000
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

ENTRYPOINT ["python3"]
CMD ["app.py"]
```

| Directive | Description |
|-----------|-------------|
| `FROM` | Base image |
| `RUN` | Execute command during build |
| `COPY` | Copy files into image |
| `ADD` | Copy + extract archives / fetch URLs |
| `WORKDIR` | Set working directory |
| `ENV` | Set environment variable |
| `ARG` | Build-time variable |
| `EXPOSE` | Document port (does not publish) |
| `USER` | Set runtime user |
| `ENTRYPOINT` | Container entrypoint (not overridden by args) |
| `CMD` | Default arguments to entrypoint |
| `HEALTHCHECK` | Container health check |
| `VOLUME` | Declare mount point |
| `LABEL` | Metadata |
| `STOPSIGNAL` | Signal to stop container |

---

## Buildah Basics

Buildah builds OCI images without a daemon. Used with Podman.

```bash
# build from Dockerfile / Containerfile
buildah bud -t myapp:latest .

# create container from image (no run)
buildah from ubuntu:22.04

# mount filesystem
buildah mount <container-id>

# run command in build container
buildah run <container-id> -- apt-get update

# copy file into container
buildah copy <container-id> ./app.py /app/

# set config
buildah config --cmd "/app/start.sh" <container-id>
buildah config --port 8080 <container-id>
buildah config --user 1000 <container-id>

# commit to image
buildah commit <container-id> myapp:latest

# push to registry
buildah push myapp:latest docker://registry.example.com/myapp:latest
```

---

## Common Patterns

### Cleanup Everything

This operates across the selected Docker daemon, not only one project. Inspect `docker system df -v` and named volumes first. `--volumes` can permanently remove database data; verify an independently restorable backup before running it.

```bash
# nuclear option — remove all containers, images, volumes, networks
docker system prune -a --volumes -f

# disk usage
docker system df
docker system df -v
```

### Health Check from CLI

```bash
docker inspect --format '{{.State.Health.Status}}' myapp
```

### Export Environment from Running Container

```bash
docker exec myapp env | sort
```

### Quick Debugging Container

```bash
# network debugging
docker run --rm -it --network container:myapp nicolaka/netshoot

# filesystem debugging
docker run --rm -it -v myapp-data:/data alpine sh
```

### Podman-Specific

```bash
# rootless — runs as your user
podman run -d --name myapp -p 8080:80 nginx:alpine

# generate systemd unit file
podman generate systemd --new --name myapp > ~/.config/systemd/user/myapp.service
systemctl --user enable --now myapp

# auto-update containers
podman auto-update

# pod (group of containers sharing network namespace)
podman pod create --name mypod -p 8080:80
podman run -d --pod mypod --name web nginx:alpine
podman run -d --pod mypod --name app myapp:latest

# login to registry
podman login registry.example.com
```

────────────────────────────────────────────────────────────────────
Source: https://mylinux.work/cheat-sheets/docker-podman-cheat-sheet/
License: Free to use and share
────────────────────────────────────────────────────────────────────
