# DevOps Docker Task

## Student Information
- **Name:** Sohaiba Nadeem
- **Student ID:** 2026-SE-33541
- **Course:** DevOps

## Application Description
This is a simple Node.js (Express) web application that displays the student's
name, student ID, course name, and a message confirming that the application
is running inside a Docker container. The app serves a single static HTML
page styled with CSS.

## Technologies Used
- Git
- GitHub
- Docker
- Docker Hub
- Node.js (Express)

## Dockerfile Explanation
- `FROM node:20-alpine` — Uses the official lightweight Node.js 20 image as the base image.
- `WORKDIR /app` — Sets `/app` as the working directory inside the container for all subsequent commands.
- `COPY package*.json ./` — Copies `package.json` (and `package-lock.json` if present) into the container first, so dependency installation can be cached separately from the rest of the code.
- `RUN npm install` — Installs the Node.js dependencies listed in `package.json`.
- `COPY . .` — Copies the rest of the application source code into the working directory.
- `EXPOSE 3000` — Documents that the container listens on port 3000.
- `CMD ["npm", "start"]` — Specifies the command that runs when the container starts, launching the Express server.

## Docker Commands

**Build the image:**
```
docker build -t sohaiba-nadeem/devops-task:v1 .
```

**Verify the image:**
```
docker images
```

**Run the container:**
```
docker run -d -p 3000:3000 --name devops-task sohaiba-nadeem/devops-task:v1
```

**Check the running container:**
```
docker ps
```

**View logs:**
```
docker logs devops-task
```

**Inspect the container:**
```
docker inspect devops-task
```

**Login to Docker Hub:**
```
docker login
```

**Tag the image:**
```
docker tag devops-task sohaiba-nadeem/devops-task:v1
```

**Push to Docker Hub:**
```
docker push sohaiba-nadeem/devops-task:v1
```

## Docker Hub
Docker Hub Repository: https://hub.docker.com/r/sohaiba-nadeem/devops-task

## How to Run
```
docker pull sohaiba-nadeem/devops-task:v1
docker run -d -p 3000:3000 --name devops-task sohaiba-nadeem/devops-task:v1
```
Then open http://localhost:3000 in your browser.

## Screenshots
Add screenshots showing:
1. GitHub repository
2. Dockerfile
3. Docker image (`docker images`)
4. Running container (`docker ps`)
5. Application in browser
6. Docker Hub repository
7. Docker pull and run from Docker Hub
