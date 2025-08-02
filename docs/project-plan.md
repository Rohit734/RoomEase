# Project Plan: RoomEase (Beginner to Advanced with Trae AI IDE)

## 🗂️ Project Directory Structure (Trae AI Monorepo)

> Keep everything modular, scalable, and easy to navigate.

roomease-monorepo/
├── apps/
│   ├── backend/
│   │   └── app/
│   │       ├── core/            # Config, settings
│   │       ├── crud/            # Business logic per feature
│   │       ├── db/              # Database session, engine
│   │       ├── models/          # SQLAlchemy models (this folder contains subfolders for each model domain, e.g., Users/users.py)
│   │       ├── routes/          # FastAPI routers with model name as prefix (e.g., users.py, booking.py)
│   │       ├── schemas/         # Pydantic schemas, grouped by model name
│   │       └── main.py          # FastAPI entrypoint
│   └── frontend/                # Flutter frontend project
│       └── lib/
│           ├── core/            # Network config, global constants
│           ├── features/        # Feature-based folders (auth, owner, tenant)
│           └── shared/          # Shared widgets, constants, helpers
├── shared/                      # Cross-platform models or constants
├── scripts/                     # Seeders, DB init, migration helpers
├── docs/                        # Documentation, plans, diagrams
├── .env                         # Environment variables
├── .gitignore                   # Git ignore rules
└── README.md                    # Project overview


## 🔰 Phase 0: Setup & Foundation (Week 1)

> **Goal**: Set up monorepo without Docker. Learn basics of FastAPI, Flutter, Git.

### ✅ Tasks

* [ ] Create monorepo structure:

  * `/apps/backend` (FastAPI)
  * `/apps/frontend` (Flutter)
  * `/shared` (shared models)
* [ ] Initialize Git, `.gitignore`, `.env`
* [ ] Set up FastAPI backend using `venv`
* [ ] Set up Flutter project (`flutter create frontend`)
* [ ] Set up local PostgreSQL manually (no Docker yet)

---

## 🚪 Phase 1: User Onboarding & Role System (Week 2-3)

> **Goal**: Users can sign up, log in, and choose a role.

### ✅ Backend (FastAPI)

* [ ] Create `User` model with `role` (Enum: OWNER, TENANT)
* [ ] Auth endpoints with JWT (register, login)
* [ ] Protect endpoints based on role

### ✅ Frontend (Flutter)

* [ ] Screens for signup, login, role selection
* [ ] JWT storage using `flutter_secure_storage`
* [ ] Navigate to role-based dashboards

---

## 🏗️ Phase 2: Owner – Building & Room Management (Week 4-5)

> **Goal**: Owners can list 1 building, 2 rooms (free tier)

### ✅ Backend

* [ ] Models: `Building`, `Room`
* [ ] CRUD APIs for both
* [ ] Media upload (images/videos)
* [ ] Room immutability (no delete/edit room number)

### ✅ Frontend

* [ ] Owner dashboard
* [ ] Forms for building/room creation
* [ ] Media picker UI

---

## 🔍 Phase 3: Tenant – Search & Booking Request (Week 6-7)

> **Goal**: Tenants can search, view, and request rooms

### ✅ Backend

* [ ] Room search endpoint (with approx. location)
* [ ] Booking request API
* [ ] Mock Razorpay payment integration
* [ ] Escrow logic (hold/release/refund)

### ✅ Frontend

* [ ] Search results screen
* [ ] Room detail screen
* [ ] Booking + payment flow
* [ ] Show booking status

---

## 💬 Phase 4: Conditional Chat & Info Reveal (Week 8)

> **Goal**: After acceptance, chat opens, contact/location revealed

### ✅ Backend

* [ ] Chat schema and API
* [ ] Conditional reveal of contact/location
* [ ] Predefined message templates

### ✅ Frontend

* [ ] Basic chat UI
* [ ] Conditional rendering of info

---

## 📢 Phase 5: Webhooks, Notifications, Status Logic (Week 9)

> **Goal**: Real-time updates using webhook + status logic

### ✅ Backend

* [ ] Webhook for payment success
* [ ] Auto-update room status
* [ ] Notification triggers

### ✅ Frontend

* [ ] Push notification (start with in-app alerts)
* [ ] Show room status labels

---

## 🐳 Phase 6: Docker & Cloud Setup (Week 10)

> **Goal**: Dockerize backend + prep for cloud

### ✅ Tasks

* [ ] Add `Dockerfile` for backend
* [ ] Add `docker-compose.yml` for DB + backend
* [ ] Move media to GCP Bucket
* [ ] Setup GCP Cloud Run, Cloud SQL (optional future step)

---

## 📈 Phase 7: Admin, Analytics, Polish (Week 11+)

> **Goal**: Enhance UX and add monitoring features

### ✅ Backend

* [ ] Admin access to view bookings/data
* [ ] Analytics: total listings/bookings
* [ ] Error logging (e.g., Sentry)

### ✅ Frontend

* [ ] Edit profile screens
* [ ] Handle errors (network, validation)
* [ ] UI polish (animations, icons)

---

## 🎯 MVP Launch Criteria

* [ ] Signup/login/roles functional
* [ ] Owner listing flow with limits
* [ ] Tenant discovery + booking
* [ ] Payments + chat + conditional reveal
* [ ] Room status + webhook updates
* [ ] Mobile app usable and intuitive
* [ ] Backend ready for Docker + future GCP deploy

---

## 🧠 Skill Growth Per Phase

| Phase | What You’ll Learn                        |
| ----- | ---------------------------------------- |
| 0     | Git, IDE, project setup, FastAPI basics  |
| 1     | Auth, JWT, role-based routing            |
| 2     | DB models, Pydantic, file uploads        |
| 3     | Search filters, payment APIs             |
| 4     | Conditional logic, real chat UX          |
| 5     | Webhooks, pub/sub events                 |
| 6     | Docker, deployment prep                  |
| 7     | Monitoring, polish, production-readiness |

---

## 📦 Tools Summary

* **Backend**: FastAPI, PostgreSQL, SQLAlchemy, Alembic
* **Frontend**: Flutter, Riverpod, GoRouter
* **Infra (Later)**: Docker, GCP (Cloud Run, Cloud SQL, Cloud Storage)
* **Payments**: Razorpay
* **Notifications**: Firebase FCM
