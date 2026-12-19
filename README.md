# EGS CHRONOS – Full-Stack Student Achievement, Skill Discovery & Placement Portal

E.G.S. Pillay Engineering College (Autonomous), Nagapattinam – Upgraded full-stack portal powered by **HTML/CSS/JS + Node.js + Express.js + MySQL (XAMPP) + bcrypt + JWT + Nodemailer (Gmail SMTP)**.

## Features
- **Preserved College Theme**: Official EGSPEC header, accreditation badges, royal-blue/gold navigation bar, animated placement ticker, stats, and responsive layout across desktop, tablet, and mobile.
- **Student Registration & Login (`register.html`, `login.html`)**: Personal email (e.g., Gmail) with 6-digit OTP verification (5-minute expiry, resend cooldown/limits, attempt limits), `bcrypt` password hashing, unique email & register number checks, and unified student access for both Achievements and Placement & Training Cell.
- **Faculty Registration & Admin Approval (`register.html`, `admin.html`)**: Faculty register with personal email, Employee ID, department, designation, and requested access (`achievements`, `placement`, or `both`). After OTP email verification, status remains `PENDING` until an Admin reviews and approves/rejects with specific permissions.
- **Super Admin & Admin Management (`admin.html`, `activate-admin.html`)**: Initial Super Admin (`futtainashraff@gmail.com`) is securely bootstrapped from `backend/.env` (no public Admin signup). Super Admin can invite additional Admins via secure activation link, customize Admin permissions, and inspect audit & email delivery logs.
- **Achievement Management (`dashboard.html`, `explore.html`, `profile.html`, `admin.html`)**: Create, edit, delete achievements with server-side certificate upload (`uploads/certificates/`), faculty verification with remarks, likes, comments, and Explore Talent filtering.
- **Placement & Training Cell (`placement.html`)**:
  - **Students**: View only eligible campus recruitment drives (matched by department, CGPA, active backlogs, graduation year), apply, and respond to interview invitations.
  - **Placement Faculty**: Create company profiles (with logo upload), publish job requirements, run automatic eligibility filtering, manually select final candidates, send automated interview invitation emails via Gmail SMTP, and track delivery status & student responses.

---

## Installation & Execution (XAMPP + Node.js)

### 1. Prerequisites
- **XAMPP** (for MySQL / MariaDB)
- **Node.js** (v18+ recommended; tested on Node v24)
- A **Gmail account with an App Password** for Nodemailer SMTP (`https://myaccount.google.com/apppasswords`)

### 2. Start MySQL in XAMPP
1. Open **XAMPP Control Panel**.
2. Click **Start** next to **MySQL** (ensure it listens on port `3306`).

### 3. Configure Environment Variables
1. Copy `backend/.env.example` to `backend/.env`.
2. Update `backend/.env`:
   - `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` (default XAMPP: `127.0.0.1`, `root`, empty password, `egs_chronos`)
   - `JWT_SECRET` (set a strong random secret)
   - `SUPER_ADMIN_EMAIL=futtainashraff@gmail.com`
   - `SUPER_ADMIN_PASSWORD=<your chosen strong initial password>`
   - `SMTP_USER` & `SMTP_PASS` (your Gmail address & 16-character Google App Password)

### 4. Install Dependencies & Initialize Database
```bash
cd backend
npm install
npm run init-db
```
*(You can also import `database/schema.sql` directly in phpMyAdmin if preferred; `npm run init-db` automatically applies `database/schema.sql`, seeds roles/permissions, and initializes the Super Admin account.)*

### 5. Start the Application
```bash
cd backend
npm start
```
Open your browser and visit:
**`http://localhost:5000`**
