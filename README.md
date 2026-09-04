# 🎓 Student ERP Website (UniScout Portal)

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20Vite%20%7C%20TypeScript%20%7C%20Tailwind-blue)](https://react.dev/)
[![Backend](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express.js-83CD29)](https://nodejs.org/)
[![Database](https://img.shields.io/badge/Database-MySQL%20%7C%20MySQL2-4479A1)](https://www.mysql.com/)
[![UI Library](https://img.shields.io/badge/UI-Shadcn%20%7C%20Radix%20UI%20%7C%20Lucide-black)](https://ui.shadcn.com/)

---

## 📌 Executive Summary & Vision

The **Student ERP Website** (powered by the **UniScout Portal**) is a comprehensive, centralized Enterprise Resource Planning (ERP) and campus management ecosystem designed to streamline university administration, academic tracking, student services, and campus engagement.

By unifying student information management, official certificate issuance, grievance redressal, scholarship workflows, noticeboard announcements, club activities, and faculty directories into a single intuitive portal, the Student ERP Website enhances operational efficiency and enriches campus life for students, faculty, and administrators.

---

## 🏗️ System Architecture & Data Flow

The Student ERP Website is built as a decoupled, multi-tier full-stack architecture comprising a modern React Single Page Application (SPA), an Express.js API server, and a MySQL relational database.

### 📐 High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph ClientLayer ["📱 Client Application (React + Vite SPA)"]
        UI["React 18 Single Page App"]
        Components["ERP Hub | Student Records | Certificate Downloader | Grievance Desk | Noticeboard | Clubs"]
        Router["React Router v6 Navigation"]
    end

    subgraph APILayer ["⚡ Backend API Gateway (Node.js + Express)"]
        Server["Express.js Server (Port 5000)"]
        Routes["API Router (/api/students)"]
        Controllers["Student Controller & Business Logic"]
        Middleware["CORS + Body Parser + Dotenv"]
    end

    subgraph DBLayer ["💾 Database Tier"]
        MySQL[("🐬 MySQL Database (students table, user records, certificates)")]
        Driver["MySQL2 Connection Pool"]
    end

    UI -->|HTTPS / REST API| Routes
    Routes --> Controllers
    Controllers --> Driver
    Driver <-->|SQL Queries| MySQL
```

---

## ✨ Key Features & ERP Modules

### 1. 👨‍🎓 Student Management System (SMS)
* **Student Directory & Profiles**: Centralized database of student records including Roll Number, Name, Branch, Batch, Academic Year, and Contact details.
* **REST API Integration**: Complete CRUD capabilities powered by Express.js and MySQL backend routes (`/api/students`).

### 2. 📄 Official Certificate Downloader
* Instant generation and downloading of official university documents:
  * **Bonafide Student Certificate**
  * **Academic Transcripts & Marksheets**
  * **Character Certificate**
  * **Digital Student ID Cards**

### 3. 🚨 Grievance & Complaint Redressal Desk
* Structured complaint submission portal allowing students to report academic, hostel, infrastructure, or administrative issues.
* Tracking status and resolving student concerns efficiently.

### 4. 💰 Scholarship & Financial Aid Management
* Online application forms for government, merit-based, and institutional scholarships.
* Document upload, eligibility check, and application tracking.

### 5. 📢 Campus Noticeboard & Announcement Hub
* Real-time official university notices, exam circulars, holiday calendars, and academic deadlines.

### 6. 🎪 Campus Life, Clubs & Events Portal
* Directory of student clubs, technical societies, and cultural organizations (`CommunitiesPage.tsx`, `ClubDetailPage.tsx`).
* Event registration, calendar syncing, and past event archives.

### 7. 👨‍🏫 Faculty & Academic Staff Directory
* Comprehensive faculty listing with designations, departments, contact emails, and office hour schedules.

### 8. 📊 Academic Reports & Analytics
* Performance analytics reports and academic summaries for faculty and administrators.

---

## 📂 Project Directory Structure

```text
UniScout_portal/
├── README.md                           # Main Project Documentation
├── package.json                        # Root project scripts
├── backend/                            # Express.js + MySQL Backend Server
│   ├── package.json                    # Backend dependencies & npm scripts
│   ├── server.js                       # Express server entry point (Port 5000)
│   ├── .env                            # Backend environment variables
│   ├── config/
│   │   └── db.js                       # MySQL database connection pool (mysql2)
│   ├── controllers/
│   │   └── students.js                 # Student data query controller
│   └── routes/
│       └── students.js                 # Student REST API endpoints (/api/students)
│
└── scout-campus-verse/                 # React + TypeScript + Vite Frontend Application
    ├── package.json                    # Frontend dependencies & Vite scripts
    ├── vite.config.ts                  # Vite build & plugin configuration
    ├── index.html                      # HTML5 entry point
    ├── public/                         # Public assets & uploaded graphics
    └── src/
        ├── App.tsx                     # Main React Router & App layout
        ├── main.tsx                    # React DOM render entry point
        ├── index.css                   # Global Tailwind CSS styles
        ├── components/
        │   ├── layout/                 # MainLayout, Sidebar, Header components
        │   ├── erp/                    # CertificateDownloader, ComplaintForm
        │   ├── profile/                # EditProfileForm component
        │   ├── auth/                   # AuthButtons component
        │   └── ui/                     # Shadcn UI primitives (Button, Card, Dialog, Table...)
        ├── pages/
        │   ├── Dashboard.tsx           # Main Student Dashboard UI
        │   ├── ErpPage.tsx             # ERP Services Central Hub
        │   ├── Students.tsx            # Student Directory & Management view
        │   ├── ComplaintFormPage.tsx   # Grievance registration page
        │   ├── ScholarshipForm.tsx     # Scholarship application page
        │   ├── NoticeboardPage.tsx     # Official Notices & Circulars
        │   ├── EventsPage.tsx          # Campus Events Calendar
        │   ├── CommunitiesPage.tsx     # Clubs & Student Societies hub
        │   ├── FacultyPage.tsx         # Faculty & Staff Directory
        │   ├── ProfilePage.tsx         # Student Profile view
        │   ├── ReportsPage.tsx         # Academic analytics reports
        │   └── Login.tsx               # User Login page
        └── lib/                        # Utility functions (`utils.ts`)
```

---

## 🛠️ Technology Stack & Libraries

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | **React 18** | UI component architecture |
| **Build Tool** | **Vite** | Fast frontend development & bundling |
| **Language** | **TypeScript / JavaScript** | Type-safe development across UI components |
| **Styling** | **Tailwind CSS** | Utility-first responsive CSS framework |
| **UI Components** | **Shadcn UI / Radix UI** | Accessible, customizable UI primitives |
| **Icons** | **Lucide React** | Clean vector iconography |
| **State & Fetching** | **TanStack React Query v5** | Server state caching & synchronization |
| **Routing** | **React Router v6** | Client-side routing and page navigation |
| **Backend Runtime** | **Node.js** | Server-side JavaScript runtime |
| **Server Framework** | **Express.js v5** | RESTful routing and HTTP middleware |
| **Database** | **MySQL** | Relational Database Management System |
| **Database Driver** | **MySQL2** | Fast MySQL client driver for Node.js |
| **Environment Config**| **Dotenv** | Secret and configuration management |

---

## 📡 API Reference & Endpoints

### 👨‍🎓 Student Endpoints (`/api/students`)

| Method | Endpoint | Description | Request Body / Query | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/students` | Fetch all student records | None | `[{ id, name, roll_no, branch, email, ... }]` |
| `GET` | `/` | API Health Check | None | `"Welcome to U-Scout API!"` |

---

## ⚙️ Environment Variables Configuration

Create a `.env` file inside the `backend/` directory:

```env
# Server Port Configuration
PORT=5000

# MySQL Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASS=your_mysql_password
DB_NAME=student_erp_db
```

---

## 🚀 Quickstart & Setup Guide

### Prerequisites
* **Node.js**: v18.0.0 or higher
* **MySQL Server**: Running instance locally or cloud database (e.g. AWS RDS, Aiven)
* **npm** package manager

---

### Step 1: Clone the Repository
```bash
git clone https://github.com/chhaviTiwari63/UniScout_portal.git
cd UniScout_portal
```

---

### Step 2: Setup Database (MySQL)
Create a MySQL database and `students` table:

```sql
CREATE DATABASE student_erp_db;
USE student_erp_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    roll_no VARCHAR(50) UNIQUE NOT NULL,
    branch VARCHAR(100),
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### Step 3: Setup & Launch Backend Server

```bash
# Navigate to the backend directory
cd backend

# Install dependencies
npm install

# Create your .env file
cp .env.example .env   # (Configure DB_HOST, DB_USER, DB_PASS, DB_NAME)

# Start development server
npm run dev
```

The Express server will start running on **`http://localhost:5000`**.

---

### Step 4: Setup & Launch Frontend Application

Open a new terminal window:

```bash
# Navigate to the frontend directory
cd scout-campus-verse

# Install dependencies
npm install

# Start Vite development server
npm run dev
```

Open your browser and navigate to **`http://localhost:8080`** (or the port indicated in Vite output).

---

## 🧪 Production Build

```bash
# Build Frontend bundle
cd scout-campus-verse
npm run build

# Start Backend Production Server
cd ../backend
npm start
```

---

## 📜 License & Credits

Distributed under the MIT License. See `LICENSE` for details.

Developed with ❤️ by **[Chhavi Tiwari](https://github.com/chhaviTiwari63)**.
