# Simple Web Project - Docker Containerization

## Project Overview

This project demonstrates how to build and containerize a simple static web application using Docker.

The application uses HTML for the web page and Docker to package the application into a container for consistent deployment.

## Technologies Used

- HTML5
- Docker
- Dockerfile
- Git
- GitHub

## Project Structure

```text
simple-web-project/
│
├── Dockerfile
├── index.html
└── README.md
```

## Project Implementation

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd simple-web-project
```

### Step 2: Build Docker Image

```bash
docker build -t simple-web-project .
```

### Step 3: Verify Docker Image

```bash
docker images
```

### Step 4: Run Docker Container

```bash
docker run -d --name simple-web-container -p 8080:80 simple-web-project
```

Note: This port mapping assumes the application listens on port 80 inside the container. Adjust it according to the Dockerfile.

### Step 5: Verify Running Container

```bash
docker ps
```

### Step 6: Access Application

Open your browser:

```text
http://YOUR_SERVER_PUBLIC_IP:8080
```

## Key Learnings

- Understanding Dockerfile structure.
- Building Docker images.
- Running Docker containers.
- Port mapping and container access.
- Managing source code using Git and GitHub.

## Project Outcome

Successfully created a simple web application and demonstrated Docker image creation and container execution.

## Author

**Prasanna NG**

Junior DevOps Engineer | AWS Cloud Enthusiast

GitHub: https://github.com/prasanna878
