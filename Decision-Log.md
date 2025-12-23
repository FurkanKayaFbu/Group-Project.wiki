# Decision Log
This page tracks the critical technical and architectural decisions made throughout the project.


# Week-1 Decisions

### Choice of Database Connectivity Library -[15.12.2025]

### Decision
   We will use the libpqxx library for connecting the C++ application to PostgreSQL.

### Reason
   It is the official C++ client for PostgreSQL, offering better stability and native support for transaction management.

### Status 
  Accepted and assigned to @UmutTopatan.




### Infrastructure and Containerization Strategy-[18.12.2025] 

### Decision

 The project will be containerized using Docker, with separate containers for the PostgreSQL database and the C++ application.

### Reason 

This ensures environment consistency across all team members' computers and simplifies the deployment process.

### Status 

Research phase completed by @fatmadoraneyFbu and merged into the project.






# Week-2 Decisions

### [Date: Dec 23, 2024]
 ### 1. Use of Docker Network - 

**Rationale:** To ensure secure and isolated communication between the C++ app and PostgreSQL containers.

**Status**: _Approved_

### 2. Implementing Docker Volumes

**Rationale:** To prevent data loss by ensuring student records are persisted even if the database container is restarted or removed.

**Status**: _Approved_

### 3. Container Image Strategy

**Rationale:** To ensure that each member will push their specific component to their individual Docker Hub accounts.

**Status**: _Approved_

### 4. Database Connectivity Library

**Rationale:** Selected libpqxx to ensure stable and efficient relational data management with PostgreSQL.

**Status**: _Approved_

You can copy and paste this directly into your GitHub Wiki! If you need any further changes, just let me know!


