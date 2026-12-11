# Final Task DumbWays DevOps Bootcamp - Adi Wijaya

This repository contains a collection of Final Tasks from the DevOps Engineering Bootcamp.

## DumbMerch Project - Deployment & Architecture Guide

This documentation provides an architectural overview, environment specifications, and deployment procedures for the **DumbMerch** application, which is distributed across three separate servers (`Gateway`, `Appserver`, and `Database`).

---

## 🏗️ Server Topology & Architecture

The system is divided into three primary servers to ensure better security, structure, and isolation:

1. **Gateway Server (`gateway`)**
   * **Components:** Web Server (Nginx / Reverse Proxy) & **Docker Private Registry** (HTTPS SSL-enabled / Passwordless).
   * **Role:** Acts as the primary entry point for user traffic and serves as the centralized Docker image storage.
2. **Appserver (`appserver`)**
   * **Components:** Node.js (v18) & Golang (v1.21).
   * **Role:** Handles Docker image builds for the Frontend (`fe-dumbmerch`) and Backend (`be-dumbmerch`), as well as running the application containers.
3. **Database Server (`database`)**
   * **Components:** PostgreSQL.
   * **Role:** Dedicated exclusively to application data storage.

---

## 📂 Final Task List & Navigation

| Project | Stage | Status |
| :--- | :--- | :--- |
| **[Project-1](./01-Provisioning)** | Provisioning | Completed |
| **[Project-2](./02-Repository)** | Repository | Completed |
| **[Project-3](./03-Servers)** | Servers | Completed |
| **[Project-4](./04-Docker-Registry-Private)** | Private Docker Registry | Completed |
| **[Project-5](./05-Deployment-Apps)** | Application Deployment | Completed |
| **[Project-6](./06-CICD)** | CI/CD | Completed |
| **[Project-7](./07-Testing)** | Testing | Completed |
| **[Project-8](./08-Monitoring)** | Monitoring | Completed |
| **[Project-9](./09-Web-Server)** | Web Server | Completed |
| **[Project-10](./10-Kubernetes)** | Kubernetes | Completed |
