# System Architecture & Requirements

This page explains the architecture and requirements of our **Student Information System (SIS)** project.  
We prepared this document together as a team to make sure our system runs properly using **Docker** and **PostgreSQL**.  
It’s basically a guide describing how our containers work and communicate with each other.

---

## 1. Project Requirements

### Functional Requirements
- The system will store and manage student information such as **ID, name, surname, and department**.  
- Users should be able to **add new students**, **list all students**, and **update** or **delete** records when necessary.  
- There should also be a **search function** to find students quickly from the database.

### Non-Functional Requirements
- **Dockerized:** Everything should run inside containers so we don’t get the “works on my computer” problem.  
- **Database:** We are using **PostgreSQL** because it’s stable and fits well with relational data.  
- **Isolation:** The app and the database must run in separate containers for **security and easier management**.  

---





## Technical Details
### C++ Container
This container is developed by **@UmutTopatan**.
It includes the main application logic, manages CRUD operations, and connects to the PostgreSQL DB using libpqxx.

## PostgreSQL Container
Managed by **@fatmadoraneyFbu**.
It stores all student data and uses Docker volumes to persist records even after container restarts.

Communication
The app connects to the database using the service name **db (port 5432)**.

Both containers are attached to the same custom network called app-network.

## Notes & Future Plans
Add environment variables for credentials instead of hardcoding them.

Write a docker-compose.yml file to automate container building and linking.

Improve error handling (for example, when the DB container isn’t ready).

Maybe add new features like sorting or exporting student lists in future updates.






## 2. System Architecture

The system has **two main containers** —  
one for the **C++ application** and another for the **PostgreSQL database**.  
They communicate with each other through a **private Docker bridge network**.

```text
+-------------------------------------------------------+
|                  DOCKER BRIDGE NETWORK                |
|                    (Name: app-network)                |
 +-----------+-------------------------------+-----------+
             |                               |
             v                               v
  +---------------------------+       +---------------------------+
  |    STUDENT APP CONTAINER  |       |    POSTGRES DB CONTAINER  |
  |      (C++ / libpqxx)      | <---> |      (Port: 5432)         |
  +---------------------------+       +---------------------------+