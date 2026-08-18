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
   <img width="1904" height="874" alt="image" src="https://github.com/user-attachments/assets/57093a54-619f-412a-85d9-720211d8879b" />

2. Dockerfile
   <img width="1355" height="779" alt="image" src="https://github.com/user-attachments/assets/b4dda588-4016-43e1-91da-03ff46612250" />

3. Docker image (`docker images`)
   <img width="1304" height="392" alt="image" src="https://github.com/user-attachments/assets/cedde83c-fc76-4fd5-808b-7bcd4245c870" />

4. Running container (`docker ps`)
   <img width="1460" height="169" alt="image" src="https://github.com/user-attachments/assets/8c7b928b-43f2-449b-88ad-2a4ddecf85cc" />

5. Application in browser
    <img width="1212" height="850" alt="image" src="https://github.com/user-attachments/assets/ce2cae46-bb1b-44b8-83fa-4cd93d50c693" />

6. Docker Hub repository
    <img width="1850" height="758" alt="image" src="https://github.com/user-attachments/assets/5c7daffb-1fe1-43d2-912e-4e7edf3e9461" />

7. Docker pull and run from Docker Hub
    <img width="1465" height="656" alt="image" src="https://github.com/user-attachments/assets/aab28e12-9796-46ae-bc81-b5e87c9022af" />

