# nodejs-demo-app
CI/CD Pipeline using GitHub Actions and Docker 
nodejs-demo-app

Project Overview

This project demonstrates automated CI/CD deployment of a Node.js application using GitHub Actions and Docker.

Technologies Used

- Node.js
- Docker
- GitHub
- GitHub Actions
- DockerHub

CI/CD Workflow

1. Push code to GitHub.
2. GitHub Actions automatically triggers.
3. Install dependencies.
4. Run tests.
5. Build Docker image.
6. Push Docker image to DockerHub.

Docker Deployment

Docker Image:
hsakthi008/nodejs-demo-app:latest

Run Application

docker pull hsakthi008/nodejs-demo-app:latest
docker run -d -p 3000:3000 hsakthi008/nodejs-demo-app:latest

Open in browser:

http://localhost:3000

Output

Hello! My CI/CD pipeline is working.
