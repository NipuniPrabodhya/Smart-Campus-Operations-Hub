# Smart Campus Operations Hub

A full-stack web application designed to streamline university campus operations by centralizing facility management, resource reservations, maintenance requests, and administrative workflows into a single platform.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.5-6DB33F?logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

Smart Campus Operations Hub provides a centralized digital environment for managing campus facilities, coordinating resource bookings, and handling maintenance and support requests.

The system is designed to improve operational efficiency, reduce manual administrative processes, and facilitate collaboration between campus users, administrators, and maintenance technicians.

The application follows a full-stack client-server architecture, combining a React frontend with a Spring Boot REST API and MongoDB database.

## Key Features

### 1. Facility Management

- Create, view, update, and delete campus facilities.
- Manage lecture halls, laboratories, meeting rooms, and equipment.
- Search facilities by name and location.
- Filter facilities by category.
- Manage facility capacity, availability, and operational status.
- View detailed facility information and usage statistics.
- Calendar-based facility visualization.
- Facility usage analytics.
- Integration with the resource booking module.

### 2. Resource Booking Management

- Submit facility reservation requests.
- Specify booking dates, time slots, purposes, and expected attendees.
- Administrative approval and rejection of booking requests.
- Track personal booking history and request status.
- Cancel existing booking requests.
- Filter bookings by pending, approved, rejected, and cancelled statuses.
- Administrative remarks for booking decisions.

### 3. Maintenance and Support Ticket Management

- Report campus incidents and maintenance issues.
- Create and track support tickets.
- Categorize requests by priority.
- View technician-assigned tickets.
- Filter tickets according to their current status.
- Track the ticket lifecycle from submission to resolution.

### 4. Authentication and User Management

- JWT-based authentication.
- Google OAuth 2.0 integration.
- Role-based application access.
- Protected application routes.
- User profile management.
- Dedicated administrative interface.
- Support for campus users, administrators, and technicians.

### 5. Dashboard and Administration

- Centralized dashboard for campus operations.
- Dedicated administrative portal.
- Role-specific access to system functionality.
- Facility and booking management interfaces.
- Maintenance request monitoring.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, JavaScript, HTML5, CSS3 |
| Build Tool | Vite |
| Routing | React Router |
| API Communication | Axios |
| UI Components | React Icons, React Toastify |
| Backend | Java 17, Spring Boot 3.2.5 |
| Security | Spring Security, JWT, OAuth 2.0 |
| Database | MongoDB |
| Data Access | Spring Data MongoDB |
| Build Management | Maven, npm |
| Web Server | Nginx |
| Containerization | Docker, Docker Compose |
| Automation | GitHub Actions |
| Version Control | Git, GitHub |

## System Architecture

```text
+--------------------------------+
|          Campus Users          |
|   Users / Admins / Technicians |
+---------------+----------------+
                |
                v
+--------------------------------+
|         React Frontend         |
|     React Router / Axios       |
|             Nginx              |
+---------------+----------------+
                |
            REST API
                |
                v
+--------------------------------+
|       Spring Boot Backend      |
|                                |
| Authentication & Authorization |
| Facility Management            |
| Booking Management             |
| Support Ticket Management      |
| User Management                |
+---------------+----------------+
                |
        Spring Data MongoDB
                |
                v
+--------------------------------+
|        MongoDB Database        |
+--------------------------------+
```

The frontend communicates with the backend through RESTful APIs. The backend handles business logic, authentication, authorization, and database operations.

Docker Compose provides a containerized environment for running the frontend, backend, and database services.

## My Contribution – Facility Management Module

My primary responsibility in this group project was the development of the **Facility Management module**, which provides centralized management of campus facilities and resources.

### Module Scope

- Facility catalogue and management functionality.
- CRUD operations for campus resources.
- Facility categorization, search, and filtering.
- Facility capacity, location, and availability management.
- Facility details and operational status visualization.
- Calendar-based facility views.
- Facility usage statistics and analytics.
- Integration with the resource reservation workflow.
- Frontend and backend communication through REST APIs.

This module provides campus users with access to available resources and enables administrators to maintain facility information through a centralized interface.



## Application Screenshots

### User Management
Manage user profiles, roles, and account information.

![User Management](screenshots/User%20Management.png)

### Facilities & Assets Management
Centralized facility catalogue with resource management, advanced search, and filtering.

![Asset Management](screenshots/Asset%20Management.png)

### Login Page
Secure authentication interface with email/password and Google OAuth 2.0 support.

![Login Page](screenshots/Login%20Page.png)

### Admin Dashboard
Centralized overview of campus operations, resource bookings, and maintenance requests.

![Admin Dashboard](screenshots/Admin%20Dashboard.png)


## Project Structure

```text
Smart-Campus-Operations-Hub/
|
|-- .github/
|   `-- workflows/
|
|-- backend/
|   |-- src/
|   |-- pom.xml
|   `-- Dockerfile
|
|-- frontend/
|   |-- src/
|   |-- package.json
|   |-- nginx.conf
|   `-- Dockerfile
|
|-- .env.example
|-- .gitignore
|-- docker-compose.yml
`-- README.md
```

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- Git
- Docker
- Docker Compose

For development without Docker:

- Java Development Kit 17
- Apache Maven
- Node.js compatible with the project's Vite version
- npm
- MongoDB

### 1. Clone the Repository

```bash
git clone https://github.com/NipuniPrabodhya/Smart-Campus-Operations-Hub.git

cd Smart-Campus-Operations-Hub
```

### 2. Configure Environment Variables

Create a `.env` file using the provided `.env.example` file as a reference.

Configure the required environment variables, including:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRATION=86400000

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

FRONTEND_URL=http://localhost:5174
BACKEND_URL=http://localhost:8081

MAX_FILE_SIZE=5MB
UPLOAD_DIR=uploads
```

Review the environment mappings in `docker-compose.yml` before starting the application. Replace hardcoded development credentials with secure values.

Never commit actual credentials or private environment files to version control.

### 3. Run with Docker Compose

Build and start the application services:

```bash
docker compose up --build -d
```

Check the container status:

```bash
docker compose ps
```

### 4. Access the Application

| Service | Address |
|---|---|
| Frontend | http://localhost:5174 |
| Backend | http://localhost:8081 |
| MongoDB | localhost:27017 |

To stop the application:

```bash
docker compose down
```

## Manual Development Setup

### Backend

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies and build the application:

```bash
mvn clean install
```

Start the Spring Boot application:

```bash
mvn spring-boot:run
```

Ensure MongoDB is running and the required application environment variables are configured.

### Frontend

Open a separate terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Use the frontend URL displayed in the terminal and ensure the API configuration points to the running backend.

## Security and Access Control

The application incorporates authentication and authorization mechanisms using:

- Spring Security.
- JSON Web Tokens (JWT).
- Google OAuth 2.0.
- Role-based access control.
- Protected frontend routes.
- Configurable Cross-Origin Resource Sharing (CORS).
- Environment-based credential configuration.

## Learning Outcomes

This project provided practical experience in:

- Full-stack web application development.
- RESTful API design and integration.
- Component-based frontend development.
- Spring Boot application development.
- NoSQL database integration.
- Authentication and authorization.
- Containerized application deployment.
- Collaborative software development using Git and GitHub.
- Integration of independently developed application modules.

## Academic Information

| | Details |
|---|---|
| Institution | Sri Lanka Institute of Information Technology (SLIIT) |
| Academic Level | Year 3, Semester 1 |
| Module | Programming Applications and Frameworks (PAF) |
| Project Type | Academic Group Project |
| Individual Contribution | Facility Management Module |
| Project Status | Completed |

## Acknowledgements

This application was developed collaboratively as an academic group project at SLIIT.

This repository serves as a personal portfolio showcase of the completed project, with particular emphasis on my individual contribution to the Facility Management module.

Credit belongs to all team members who contributed to the design, development, integration, and completion of the system.

**Original Group Repository:**  
[Smart Campus Operations Hub – Team Repository](https://github.com/Liyanage-RP/Smart-Campus-Operations-Hub)

---

Developed as part of the Programming Applications and Frameworks module at SLIIT.