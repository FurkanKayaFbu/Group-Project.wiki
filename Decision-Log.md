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

**Status:** *Done*

### 4. Persistence with Docker Volumes
**Rationale:** It was decided to map the PostgreSQL data directory to a local volume to prevent data loss during container restarts or updates.

**Status:** *Approved*

### 5. Consolidation of Initial Feature Set
**Decision:** It was decided to merge the initial core database operations (Database Connection, Student Create, Read, Update, and Delete operations) into a single comprehensive Pull Request (PR).

**Rationale:** This approach ensured that the core system architecture was fully functional and verified as a single unit before moving on to the CI/CD and DevOps integration phase. 

**Status:** *Completed and Merged*



## Week-4 Decisions

**[Date: Jan 5, 2026]**

### 1. Project Documentation Standards
* **Decision:** We decided to split the documentation into four mandatory files: README.md (Overview), INSTALL.md (Technical Setup), MANUAL.md (Usage Guide), and CONTRIBUTING.md (Workflow Standards).
* **Rationale:** To meet university submission standards and ensure that a user who has never seen the code can install and run it without help.
* **Status:** Completed by @FurkanKayaFbu.

### 2. Semantic Versioning and Final Release
* **Decision:** Agreed on using the `v1.0` tag for our official release.
* **Rationale:** To freeze the code at its most stable state for grading and to differentiate the final product from intermediate development builds.
* **Status:** In Progress (Scheduled for Jan 9).


### 3. Code Freeze and Integration Testing
* **Decision:** A strict code freeze was implemented starting Wednesday to focus solely on final integrated testing.
* **Rationale:** To prevent last-minute bugs from affecting the final demo and to ensure 100% stability.
* **Status:** Approved.

### 4. MIT Licensing
* **Decision:** Officially adopted the MIT License for the repository.
* **Rationale:** To comply with professional open-source software practices and repository requirements.
* **Status:** Implemented.

### 5. Final Code Alignment and Collaborative Review
* **Decision:** Conducted a physical team meeting at the university library to perform a final synchronized code review and documentation alignment.
* **Rationale:** To ensure all deliverables (code, docker config, and documentation) strictly follow the instructor's latest guidelines and to verify cross-container communication in a collaborative environment.
* **Status:** Completed 

