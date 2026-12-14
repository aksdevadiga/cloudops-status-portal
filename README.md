# CloudOps Status Portal

A Python Flask application built to practise Docker containerization, Git, Jenkins CI/CD, and Kubernetes deployment.

## Project Objectives

- Containerize a Flask application using Docker.
- Manage source code using Git and GitHub.
- Build and publish versioned Docker images.
- Automate build and deployment using Jenkins.
- Deploy and manage the application using Kubernetes.

## Application Details

Application: CloudOps Status Portal

Current version: 1.0.0

Framework: Python Flask

Port: 5000

## Available Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns application information |
| `/health` | Returns application health status |
| `/info` | Returns version and environment information |

## Project Structure

```text
cloudops-status-portal/
├── .dockerignore
├── Dockerfile
├── app.py
├── requirements.txt
└── README.md
