# Multi-Stage Docker Containerization

## Project Overview
A Node.js Express application containerized using a multi-stage Docker build.

## Features
- Multi-stage Dockerfile
- Lightweight Node.js Alpine image
- Non-root user for security
- Health check endpoint
- Docker Compose with PostgreSQL
- Persistent database volume
- Docker ignore configuration

## Endpoints
- `/` - Application status
- `/health` - Health status

## Technologies
- Node.js
- Express.js
- Docker
- Docker Compose
- PostgreSQL

## Run the Project
docker compose up --build

## Stop the Project
docker compose down

## Author
Abirami K
