# Docker-Compose-Node-Redis-Views-Counter

## Description

This is a simple Node.js application that counts the number of visits using Redis.

## Tech Stack

- Node.js
- Redis
- Docker
- Docker Compose

## How to Run

```bash
docker compose up -d
```

Then open:
http://localhost:8080

## Project Structure

- Dockerfile → builds the Node.js app
- docker-compose.yml → runs Node + Redis
- home.js → main application logic

## Features

- Visit counter using Redis
- Containerized with Docker
- Multi-service setup using Docker Compose
