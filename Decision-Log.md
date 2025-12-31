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


## Week-3 Decisions

[Date: Dec 31, 2025]

### 1. Database Library Integration (libpqxx)
**Rationale:** libpqxx was officially integrated to handle PostgreSQL connections. It was decided to use standard connection strings for flexibility across different environments.

**Status:** *Approved & Implemented*

### 2. CRUD Operation Workflow
**Rationale:** To ensure data integrity, the student insertion (Create) logic includes manual verification steps before finalizing the transaction in the database.

**Status:** *Approved*

### 3. Git Flow & Pull Request Strategy
**Rationale:** After merging the initial large feature, the team decided to follow a strict "one feature per PR" rule for the remaining tasks to facilitate better code reviews and CI/CD testing.

**Status:** *In Progress*

### 4. Persistence with Docker Volumes
**Rationale:** It was decided to map the PostgreSQL data directory to a local volume to prevent data loss during container restarts or updates.

**Status:** *Approved*

### 5. Consolidation of Initial Feature Set
**Decision:** It was decided to merge the initial core database operations (Database Connection, Student Create, Read, Update, and Delete operations) into a single comprehensive Pull Request (PR).

**Rationale:** This approach ensured that the core system architecture was fully functional and verified as a single unit before moving on to the CI/CD and DevOps integration phase. 

**Status:** *Completed and Merged*

