# TaskTrack API
A lightweight Task Management REST API containerized with Docker.
It demonstrates how to package a Node.js application into a portable,
reproducible environment that runs identically on any machine.

## Tech Stack
- Node.js 20
- Express
- Docker (Multi-stage build)

## How to Build and Run with Docker

### 1. Build the image:
```bash
docker build --load -t tasktrack-api .
Status: Docker containerization complete and tested.

##  Deployment on VPS

For this assignment the project was deployed on a Linux Virtual Machine using iximiuz Labs

Steps taken to deploy:

1. Started an Ubuntu Docker Playground instance.
2. Verified that Git and Docker are installed (git --version and docker --version).
3. Cloned the repository onto the server: git clone https://github.com/Nouran-Mohammed25/tasktrack-api.git.
4. Built the Docker image from the repo: docker build -t tasktrack-app .
5. Ran the container in the background on port 3000: docker run -d -p 3000:3000 --name my-tasktrack-app tasktrack-app.
6. Verified the container is running and healthy using docker ps.
7. Tested the API response directly from the server terminal using curl http://docker-01:3000. The API responded successfully.

URL
http://docker-01:3000
