# Decision Log
This page tracks the critical technical and architectural decisions made throughout the project.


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