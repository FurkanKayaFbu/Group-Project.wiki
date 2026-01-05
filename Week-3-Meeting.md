
# WEEK 3 MEETING

**[DATE: DECEMBER 29, 2025]**

### Attendees
* **@FurkanKayaFbu** (Student 1 - Project Manager)
* **@fatmadoraneyFbu** (Student 2 - Docker & DevOps Engineer)
* **@UmutTopatan** (Student 3 - C++ Developer)

### Agenda
1. Transitioning to core C++ development and PostgreSQL database integration.
2. Setting up the CI/CD pipeline for automated builds.
3. Defining the communication layer between the application and database.

### Summary of Discussions & Decisions
* **Architecture:** Confirmed the logic for how the C++ application will communicate with the PostgreSQL container using the `libpqxx` driver.
* **CI/CD Integration:** Decided to implement GitHub Actions immediately to catch build errors early in the development cycle.
* **Coding Standards:** Agreed on following Modern C++ standards (C++11 or higher) and ensuring all functions have proper exception handling and logging.
* **Database Access:** Formally selected `libpqxx` as the primary driver for all database transactions to ensure stable performance.

### Task Status & Distribution
* **@fatmadoraneyFbu:** Responsible for the CI/CD pipeline setup and ensuring Docker Hub image synchronization.
* **@UmutTopatan:** Implement the core CRUD operations and the database connection layer.
* **@FurkanKayaFbu:** Manage the Project Board, perform code reviews, and maintain technical documentation.

**[DEADLINE: JANUARY 2, 2026]**

**Meetings Link:** https://github.com/FurkanKayaFbu/Group-Project/discussions/32

