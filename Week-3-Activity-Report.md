# ACTIVITY REPORT - WEEK 3

**Date Range:** 27.12.2025 - 02.01.2026

## Project Management
This week focused on the successful integration of core database functionalities and the establishment of a robust CI/CD pipeline. As Project Manager, I coordinated the merging of CRUD operations into the main development branch and managed repository security by configuring encrypted secrets for Docker Hub authentication. We strictly followed semantic commit standards and conducted thorough technical reviews for all Pull Requests to maintain high code quality.

## Tasks Completed

### @FurkanKayaFbu (Student 1)
* **Security & DevOps Management:** Configured GitHub Actions secrets (`DOCKER_USERNAME` and `DOCKER_PASSWORD`) to enable secure, automated image deployments to Docker Hub.
* **PR Coordination:** Supervised the consolidation of initial features and managed the conflict resolution process for the CI/CD workflow.
* **Wiki Maintenance:** Updated the Decision Log and Technical Notes regarding the selection of libpqxx and Docker volume strategies.
* **Quality Assurance:** Performed formal code reviews (Approve/Request Changes) on all infrastructure-related Pull Requests.

### @fatmadoraneyFbu (Student 2)
* **Automated Pipelines:** Developed and debugged the GitHub Actions workflow to automate the C++ build process using CMake.
* **Docker Hub Integration:** Implemented the automated "build and push" mechanism, ensuring the latest project images are always available in the cloud.
* **Environment Stability:** Refined `docker-compose.yml` to ensure seamless communication between the application and database containers.

### @UmutTopatan (Student 3)
* **Database Implementation:** Completed the core CRUD (Create, Read, Update, Delete) operations using the libpqxx C++ library.
* **Connectivity Verification:** Validated the database connection strings and ensured data persistence through Docker volumes.
* **Feature Consolidation:** Worked with the team to merge individual feature branches into a single, functional codebase.

## Ongoing Tasks
_None_

