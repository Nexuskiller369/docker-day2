\# Docker Day 2 — Building My First Docker Image



\## Project Overview

Built and deployed my first custom Docker image using NGINX and a simple HTML webpage.



\## Technologies Used

\- Docker

\- Dockerfile

\- NGINX

\- HTML

\- Docker Hub



\## Base Image

`nginx:latest`



\## Dockerfile Instructions

\- `FROM` — Selects the base image.

\- `WORKDIR` — Sets the working directory.

\- `COPY` — Copies index.html into the image.

\- `EXPOSE` — Documents the intended container port.



\## Project Structure

```text

docker-day2/

├── Dockerfile

├── index.html

└── README.md

```



\## Build Docker Image

```bash

docker build -t my-nginx-app:v1 .

```



\## Run Container

```bash

docker run -d -p 8080:80 --name myapp my-nginx-app:v1

```



\## Test Application

Open http://localhost:8080



Expected output:

\*\*Hello from Docker!\*\*



\## Docker Hub

Repository: https://hub.docker.com/repository/docker/nexus3690/my-nginx-app



\## Cleanup

```bash

docker stop myapp

docker rm myapp

```



\## What I Learned

\- Understanding Dockerfiles.

\- Docker image layers and build context.

\- Building custom Docker images.

\- Image tagging and versioning.

\- Uploading images to Docker Hub.

\- Running containers and mapping ports.

