# SpringBoot_FSAD

## Overview

This repository contains a multi-part application with:
- `backend/coreservices`: Spring Boot application with PostgreSQL and JWT support
- `backend/gateway`: FastAPI gateway for frontend/back-end request forwarding
- `frontend`: React application built with Vite

## Project Structure

- `backend/coreservices`
  - Spring Boot backend application
  - Maven wrapper available at `mvnw` and `mvnw.cmd`
  - Uses PostgreSQL configuration in `src/main/resources/application.properties`
- `backend/gateway`
  - Python FastAPI gateway
  - Runs on `http://localhost:8000`
  - Uses `uvicorn` and `fastapi`
- `frontend`
  - React + Vite application
  - Runs on `http://localhost:5173`

## Prerequisites

- Java 25 or later
- Maven
- Python 3.11+ (or compatible)
- Node.js and npm
- PostgreSQL

## Database Setup

1. Create PostgreSQL database `sec913mth`
2. Configure database credentials in `backend/coreservices/src/main/resources/application.properties` if needed
3. (Optional) Seed initial roles, menus, and users using SQL from `backend/coreservices/Readme.txt`

Example SQL from `backend/coreservices/Readme.txt`:

```sql
CREATE DATABASE sec913mth;

INSERT INTO roles (role, rolename) VALUES
(1, 'User'),
(2, 'Manager'),
(3, 'Admin');

INSERT INTO rolesmapping (mid, role) VALUES
(1, 1),
(2, 1),
(5, 1),
(1, 2),
(2, 2),
(3, 2),
(5, 2),
(1, 3),
(2, 3),
(3, 3),
(4, 3),
(5, 3);

INSERT INTO menus (mid, icon, menu) VALUES
(1, 'dashboard.png', 'Dashboard'),
(2, 'mytask.png', 'My Task'),
(3, 'taskmanager.png', 'Task Manager'),
(4, 'usermanager.png', 'User Manager'),
(5, 'myprofile.png', 'My Profile');

INSERT INTO users (email, fullname, password, phone, role, status) VALUES
('elan77@gmail.com', 'elango', '1234', '9488363541', 3, 1),
('manager@gmail.com', 'manager', '1234', '989898989', 2, 1),
('user@gmail.com', 'user', '1234', '7676767676', 1, 1);
```

## Run Backend

From `backend/coreservices`:

```powershell
cd backend/coreservices
./mvnw spring-boot:run
```

The backend will start on `http://localhost:8004`.

## Run Gateway

From `backend/gateway`:

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python run.py
```

The gateway runs on `http://localhost:8000` and forwards requests to the Spring Boot backend.

## Run Frontend

From `frontend`:

```powershell
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173`.

## Notes

- Allow CORS from `http://localhost:5173` in `backend/gateway/main.py`
- The Spring Boot backend uses PostgreSQL at `jdbc:postgresql://localhost:5432/sec913mth`
- Update any credentials or ports in configuration files before running
