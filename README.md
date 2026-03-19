# CI/CD Docker Application

## Overview
This project demonstrates a CI/CD pipeline using GitHub Actions to build and deploy a Dockerized web application.

## Tech Stack
- Docker
- GitHub Actions
- Nginx

## Features
- Automated build pipeline
- Containerized deployment
- Simulated security scanning

## Pipeline Flow
Code Push → Build → Run → Validate

## How to Run Locally
docker build -t app .
docker run -d -p 8080:80 app

Then open:
http://localhost:8080