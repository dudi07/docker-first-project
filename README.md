# 🐳 Docker & Kubernetes Deep Dive: Kafka Product Consumer

Welcome to the **Docker & Kubernetes Deep Dive** project! This repository serves as a hands-on exploration of containerization and orchestration using a Spring Boot application integrated with Apache Kafka and PostgreSQL.

## 🚀 Project Overview

The core of this project is a **Kafka Product Consumer** service built with Spring Boot. It is designed to demonstrate the end-to-end lifecycle of a modern microservice, from local development to cloud-native deployment.

### 🎯 Learning Objectives

- **Docker Mastery**: 
    - Writing efficient `Dockerfiles`.
    - Understanding multi-stage builds.
    - Managing multi-container environments with `Docker Compose`.
    - Network and Volume management.
- **Kubernetes Orchestration**:
    - Deploying services to a K8s cluster.
    - Managing configurations with ConfigMaps and Secrets.
    - Implementing service discovery and load balancing.
    - Scaling and self-healing mechanisms.
- **Event-Driven Architecture**:
    - Integrating Spring Boot with Apache Kafka.
    - Consuming and validating product data in real-time.
- **Data Persistence**:
    - Connecting to a containerized PostgreSQL database.
    - Managing database migrations and persistent storage.

## 🛠 Tech Stack

- **Framework**: Spring Boot 3.2.4
- **Language**: Java 17
- **Messaging**: Apache Kafka
- **Database**: PostgreSQL
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **Build Tool**: Maven

## 🏗 Getting Started

### Prerequisites

- Docker Desktop / Rancher Desktop
- Kubernetes (kubectl)
- Java 17+
- Maven 3.6+

### Local Development

1. **Clone the repository**:
   ```bash
   git clone git@github.com:dudi07/docker-first-project.git
   cd docker-first-project
   ```

2. **Build the application**:
   ```bash
   mvn clean install
   ```

3. **Run with Docker Compose (Coming Soon)**:
   ```bash
   docker-compose up -d
   ```

## 🗺 Roadmap

- [x] Initial Spring Boot Setup
- [ ] Dockerfile Implementation
- [ ] Docker Compose Orchestration (Kafka, Postgres, App)
- [ ] Kubernetes Manifests (Deployments, Services)
- [ ] Helm Chart Integration
- [ ] CI/CD Pipeline Setup

---
*Follow along as we dive deep into the world of containers and orchestration!*
