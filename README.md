# Docker Basics - Python Hello World

## Project Overview

This project demonstrates how to containerize a simple Python application using Docker.

The application prints:

```python
print("Hello World")
```

In this project, I learned how to:
- Write a Dockerfile
- Build a Docker image
- Run a Docker container
- Push the Docker image to Docker Hub

---

## Project Structure

```
docker-basics-python/
├── app.py
├── Dockerfile
└── README.md
```

---

## Application

**app.py**

```python
print("Hello World")
```

---

## Dockerfile

```dockerfile
FROM ubuntu:latest

WORKDIR /app

COPY . /app

RUN apt-get update && apt-get install -y python3 python3-pip

ENV NAME=World

CMD ["python3", "app.py"]
```

---

## Build the Docker Image

```bash
docker build -t <your-dockerhub-username>/docker-basics-python .
```

Example:

```bash
docker build -t preethamthyagarthy/docker-basics-python .
```

---

## Run the Docker Container

```bash
docker run <your-dockerhub-username>/docker-basics-python
```

### Output

```
Hello World
```

---

## Push the Image to Docker Hub

Login to Docker Hub:

```bash
docker login
```

Push the image:

```bash
docker push <your-dockerhub-username>/docker-basics-python
```

---

## Learning Outcome

By completing this project, I learned how to:

- Containerize a Python application using Docker
- Write a basic Dockerfile
- Build a Docker image
- Run a Docker container
- Push a Docker image to Docker Hub
