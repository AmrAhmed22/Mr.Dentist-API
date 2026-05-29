# 🦷 Mr. Dentist — Clinic Management API

<div align="center">

**A backend REST API for a dental clinic management system built with Node.js, Express, and MongoDB.**

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.x-000000?logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb)](https://www.mongodb.com/atlas)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)

---

## Overview

Mr. Dentist is a multi-branch dental clinic management REST API that handles the full patient journey — from registration and doctor discovery through appointment booking and post-visit reviews. The API enforces role-based access control (Patient, Doctor, Admin) across every endpoint and features a shift-based scheduling engine with database-level double-booking prevention.

---

## Features

- **🔐 JWT Authentication** — Secure registration, login, and token-based session management
- **👥 Role-Based Access Control** — Three roles (Patient, Doctor, Admin) with granular permissions
- **🏥 Multi-Branch Management** — Administer multiple clinic locations with dedicated contact info
- **📅 Smart Appointment Booking** — Shift-aware slot generation with compound-index double-booking prevention
- **⭐ Review System** — Patient ratings (1–5) with duplicate-review prevention
- **📸 Profile Picture Upload** — Cloudinary-powered image storage
- **🛡️ Rate Limiting** — 100 requests per 15 minutes per IP
- **⚠️ Global Error Handling** — Centralized middleware with environment-aware stack traces
- **🔄 ACID Transactions** — MongoDB multi-document transactions for cross-collection operations

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **API** | Node.js 18+, Express 5 |
| **Database** | MongoDB Atlas (Replica Set), Mongoose 9 |
| **Auth** | JWT, bcrypt |
| **Cloud** | Cloudinary (image storage) |
| **Dev Tools** | Nodemon |

---

## Architecture

```
┌─────────────────────────────────────────────┐
│             Service Layer                   │
│   Routes → Middleware → Controllers         │
│   (JWT Auth · RBAC · Rate Limit · Errors)   │
├─────────────────────────────────────────────┤
│           Data Access Layer                 │
│   Repositories → Mongoose Models → MongoDB  │
└─────────────────────────────────────────────┘
```

---

## Prerequisites

- **Node.js** ≥ 18.0.0
- **npm** ≥ 9.0.0
- **MongoDB Atlas** account (or local MongoDB with replica set for transactions)
- **Cloudinary** account (for profile picture uploads)

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/OmarElsheikh7/Mr.Dentist-API.git
cd Mr.Dentist-API
```

### 2. Install Dependencies

```bash
npm install
```

---

## Configuration

Create a `.env` file in the project root:

```env
# Server
PORT=5000

# Database
MONGO_URL=mongodb://username:password@host1:27017,.../?replicaSet=atlas-xxxxx&authSource=admin

# Authentication
JWT_SECRET=your_strong_secret_key_here
JWT_EXPIRES_IN=7d

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_SECRET_KEY=your_api_secret
```

> ⚠️ **Never commit `.env`.** It is already listed in `.gitignore`.

---

## Usage

**Development mode** (with hot-reload):

```bash
npm run dev
```

**Production mode:**

```bash
npm start
```

The API server starts on `http://localhost:5000`.

### Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `nodemon Index.js` | Start dev server with auto-reload |
| `start` | `node Index.js` | Start production server |

---

## Project Structure

```
Mr.Dentist-API/
├── Index.js                     # Entry point
├── package.json                 # Dependencies
├── .env                         # Environment config (not committed)
├── enums/
│   └── shift.enum.js            # Shift definitions (Morning/Afternoon/Night)
├── DataAccessLayer/
│   ├── Helper/
│   │   └── SlotsHelper.js       # Slot generation logic
│   ├── Models/                  # Mongoose schemas
│   │   ├── User.js
│   │   ├── Doctor.js
│   │   ├── Patient.js
│   │   ├── Appointment.js
│   │   ├── Review.js
│   │   └── ClinicBranch.js
│   └── Repositories/            # DB query functions
│       ├── UserRepository.js
│       ├── DoctorRepository.js
│       ├── PatientRepository.js
│       ├── AppointmentRepository.js
│       ├── ReviewRepository.js
│       └── ClinicBranchRepository.js
├── ServiceLayer/
│   ├── Controllers/             # Request/response handlers
│   ├── Helpers/                 # JWT & Cloudinary utilities
│   ├── Middleware/              # Auth & error middleware
│   └── Routes/                  # Express route definitions
└── docs/                        # Project documentation
```

---

## API Reference

| Group | Base Path | Key Endpoints |
|-------|-----------|---------------|
| **Auth** | `/api/auth` | `POST /register`, `POST /login`, `GET /profile`, `PUT /profile`, `PATCH /profile/updatepassword`, `PUT /profile/upload-picture` |
| **Doctors** | `/api/doctors` | `GET /`, `GET /:id`, `POST /` (admin), `PUT /:id`, `DELETE /:id` (admin), `GET /reviews` (doctor) |
| **Patients** | `/api/patients` | `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id` (admin), `GET /reviews` (patient) |
| **Branches** | `/api/clinicBranches` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id` (admin only) |
| **Appointments** | `/api/appointments` | `POST /:id` (book), `POST /Availableslots/:id`, `GET /patient/appointments`, `GET /doctor/appointments`, `PUT /:id`, `DELETE /:id` (admin) |
| **Reviews** | `/api/reviews` | `POST /:id` (create), `PUT /:id` (update) |

> 📖 Full API documentation is available in [`docs/05-api-documentation.md`](docs/05-api-documentation.md).

---

<div align="center">
  <sub>Built with ❤️ by the Mr. Dentist Development Team</sub>
</div>
