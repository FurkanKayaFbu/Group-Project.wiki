# Decision Log
This page tracks the critical technical and architectural decisions made throughout the project.

**[15.12.2025]** - Choice of Database Connectivity Library

### Decision
   We will use the libpqxx library for connecting the C++ application to PostgreSQL.

### Reason
   It is the official C++ client for PostgreSQL, offering better stability and native support for transaction management.

### Status 
  Accepted and assigned to @UmutTopatan.