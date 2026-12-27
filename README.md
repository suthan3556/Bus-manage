# VCET College Bus Attendance Management System (Bus E46)

A complete local **MERN Stack** application (MongoDB, Express.js, React + Vite, Node.js) for managing **VCET College Bus E46** student attendance, separate Admin and Student portals, request management, and real-time analytics.

## Features

- **Separate Role-Based Portals & JWT Security**
  - Admin routes: `/admin/login`, `/admin/dashboard`, `/admin/students`, `/admin/attendance`, `/admin/bus-stops`, `/admin/requests`, `/admin/bus-details`, `/admin/reports`, `/admin/settings`, `/admin/profile`
  - Student routes: `/student/login`, `/student/dashboard`, `/student/attendance`, `/student/history`, `/student/requests`, `/student/profile`
  - Server-side JWT verification and role authorization on every endpoint
  - Passwords hashed with `bcryptjs`
  - Distinct browser storage keys for Admin and Student sessions
- **Student Self-Attendance**
  - Students mark attendance from their portal without location tracking
  - Attendance is associated with the student's **latest assigned bus stop** from MongoDB
  - Enforces one record per student per date via MongoDB unique index `{ studentId: 1, attendanceDate: 1 }`
  - Students cannot mark attendance for others, change their assigned stop, or edit/delete submitted attendance
- **Seven Default E46 Bus Stops**
  1. PARAPALAYAM
  2. ELLAKADAI
  3. MANKARADU
  4. MODAKURICHI
  5. 46-PUDUR
  6. AANAKALPALAYAM
  7. ERODE COLONY
  - Admins manage each stop's sequence, pickup time, and landmark from **Bus Stop Management**.
- **No Fake Student Records**
  - Seeding creates only the default Admin account, Bus `E46`, the 7 default bus stops, and default system settings. Add actual students from the Admin portal.
- **Request Management**
  - Students submit `Bus Stop Change`, `Bus Join`, `Bus Leave`, or `Other` requests
  - Approving a `Bus Stop Change` request automatically updates the student's `assignedBusStop` in MongoDB
- **Exports & Backups**
  - Admin can export Attendance CSV, Students CSV, and a JSON backup (password hashes excluded)

## Tech Stack

- **Frontend**: React.js, Vite, CSS, React Router DOM, Axios, Lucide React
- **Backend**: Node.js, Express.js, Helmet, CORS, Express Rate Limit
- **Database**: Local MongoDB + Mongoose
- **Auth**: JWT + bcryptjs

## Project Structure

```text
vcet-bus-attendance/
  frontend/
    src/
      components/
      context/
      hooks/
      layouts/
      pages/
        admin/
        student/
      services/
      utils/
      App.jsx
      main.jsx
      index.css
  backend/
    config/
    controllers/
    middleware/
    models/
    routes/
    seed/
    services/
    utils/
    server.js
  README.md
  .gitignore
```

## Setup & Running Locally

### 1. Prerequisites
- Node.js (v18+)
- Local MongoDB running on `mongodb://127.0.0.1:27017`

### 2. Configure Environment
Copy `backend/.env.example` to `backend/.env` (already created for local dev) and adjust `JWT_SECRET` or `MONGODB_URI` if needed.

### 3. Install Dependencies
```bash
cd vcet-bus-attendance/backend
npm install

cd ../frontend
npm install
```

### 4. Seed Default Bus E46, 5 Stops & Admin Account
```bash
cd vcet-bus-attendance/backend
npm run seed
```

Default Admin Credentials (from `backend/.env`):
- **Email**: `admin@vcet.edu`
- **Password**: `Admin@123`

*(Change the admin password after first login in Admin Profile or Settings.)*

### 5. Start Backend & Frontend
Terminal 1 (Backend API on `http://localhost:5000`):
```bash
cd vcet-bus-attendance/backend
npm run dev
```

Terminal 2 (Frontend Vite app on `http://localhost:5173`):
```bash
cd vcet-bus-attendance/frontend
npm run dev
```

Open `http://localhost:5173` in your browser.
