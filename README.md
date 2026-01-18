# TimelyTies Project Setup Guide

This guide describes the project structure and components, and provides step-by-step instructions on how to run the application properly.

## 📁 Components Overview

The project is structured as a mono-repo containing three main components:

1.  **Backend (`/backend`)**
    *   **Tech Stack:** Node.js, Express, Prisma (ORM), PostgreSQL.
    *   **Purpose:** Provides the REST API for both the user and admin frontends. It handles authentication, data management, and business logic.
    *   **Key Files:** `index.js` (Entry point), `prisma/` (Database schema), `docker-compose.yml` (Infrastructure).

2.  **User Frontend (`/frontend`)**
    *   **Tech Stack:** Next.js (v12), Material UI, Tailwind CSS, Redux Toolkit.
    *   **Purpose:** The main web interface for end-users (students/professionals).
    *   **Running Port:** `3001` (by default).

3.  **Admin Frontend (`/admin-frontend`)**
    *   **Tech Stack:** Next.js (v12), Material UI, Tailwind CSS, Redux.
    *   **Purpose:** The dashboard for administrators to manage the platform.
    *   **Running Port:** `3005` (by default).

---

## � Architecture & Connectivity

The components communicate as follows on your local machine:

| Component | Runs On (Local) | Connects To (Local) | URL |
| :--- | :--- | :--- | :--- |
| **Backend API** | `localhost:5000` | PostgreSQL Database (`localhost:5432`) | `http://localhost:5000` |
| **User Frontend** | `localhost:3001` | Backend API (`localhost:5000/api/v1`) | `http://localhost:3001` |
| **Admin Frontend** | `localhost:3005` | Backend API (`localhost:5000/api/v1`) | `http://localhost:3005` |
| **Database (Docker)** | `localhost:5432` | N/A | `postgres://localhost:5432` |

---

## �🚀 Step-by-Step Run Instructions

### Prerequisites
*   **Node.js** (v14 or higher)
*   **npm** (v6 or higher)
*   **Docker Desktop** (required for the PostgreSQL database)

---

### Step 1: Start the Database (PostgreSQL)

The backend relies on a PostgreSQL database. The easiest way to run this is via Docker.

1.  Open your terminal and navigate to the `backend` directory:
    ```bash
    cd backend
    ```

2.  Start the PostgreSQL container:
    ```bash
    docker-compose up -d postgres
    ```
    *(Note: This starts Postgres on port `5432` and pgAdmin on port `5555`. If you want to run the backend API in Docker as well, you can just run `docker-compose up -d`)*

---

### Step 2: Set Up and Run Backend

1.  Ensure you are in the `backend` directory.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  **Database Setup:** Ensure your `.env` file is configured (`DATABASE_URL` should point to your local Postgres instance). If this is a fresh setup, you might need to push the Prisma schema to the DB:
    ```bash
    npx prisma db push
    ```
    *(Or `npx prisma migrate dev` if you are using migrations)*
4.  Start the development server:
    ```bash
    npm run dev
    ```
    ✅ **The Backend should now be running on `http://localhost:5000`**

---

### Step 3: Set Up and Run User Frontend

1.  Open a **new terminal** window/tab.
2.  Navigate to the `frontend` directory:
    ```bash
    cd frontend
    ```
3.  Install dependencies:
    ```bash
    npm install
    ```
4.  Start the development server:
    ```bash
    npm run dev
    ```
    ✅ **The User Frontend should now be accessible at `http://localhost:3001`**

---

### Step 4: Set Up and Run Admin Frontend

1.  Open another **new terminal** window/tab.
2.  Navigate to the `admin-frontend` directory:
    ```bash
    cd admin-frontend
    ```
3.  Install dependencies:
    ```bash
    npm install
    ```
4.  Start the development server:
    ```bash
    npm run dev
    ```
    ✅ **The Admin Frontend should now be accessible at `http://localhost:3005`**

---

## 🛠 Troubleshooting

*   **Port Conflicts:** If `3001` or `3005` are taken, check `package.json` scripts in the respective frontend folders to change the `-p` port flag.
*   **Database Connection:** If the backend fails to connect to the DB, ensure Docker is running and the `DATABASE_URL` in `backend/.env` matches the credentials in `backend/docker-compose.yml`.
    *   Default from `docker-compose.yml`: `postgresql://postgres:postgres@localhost:5432/dojo`

---

## 🔑 Credentials & Access

### 1. Database (PostgreSQL)
*   **Host:** `localhost`
*   **Port:** `5432`
*   **User:** `postgres`
*   **Password:** `postgres`
*   **Database:** `dojo`

### 2. pgAdmin (Database Management UI)
*   **URL:** `http://localhost:5555`
*   **Email:** `pgadmin4@pgadmin.org`
*   **Password:** `admin`

### 3. Application Admins
There is no default admin account Pre-seeded. However, the system allows creating an admin via the API directly.

**To create your first Admin account:**
Run the following curl command in your terminal:
```bash
curl -X POST http://localhost:5000/api/v1/auth/signup \
-H "Content-Type: application/json" \
-d '{
    "email": "admin@local.test",
    "password": "Password@123",
    "name": "Super Admin",
    "phone": "9999999999",
    "location": "Localhost",
    "pincode": "123456",
    "userType": "admin"
}'
```
*   **Login using:**
    *   **Email:** `admin@local.test`
    *   **Password:** `Password@123`
    *   **Frontend:** Use the Admin Panel at `http://localhost:3005`

### 4. Test User (for User Frontend)
You can create a regular user similarly, or register via the User Frontend (`http://localhost:3001`).
*   **Sample User Login** (if you create one via signup):
    *   **Email:** `user@local.test`
    *   **Password:** `Password@123`
