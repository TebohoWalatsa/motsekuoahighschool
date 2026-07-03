# NXThighschool – High School Management System

## Overview

NXThighschool is a full-stack school management application for **Motsekuoa High School**.
- **Frontend**: React 19 + TypeScript, built with Vite.
- **Backend**: Python FastAPI, backed by Google Firestore.
- **Authentication**: Firebase Auth (Google sign-in, email link, ID token verification).

It supports student records, admissions, staff management, subject catalogues, classes with auto-generated timetables, marks/assessments, and a student self-service portal.

---

## Quick Start

### Prerequisites

- Node.js 18+ and npm
- Python 3.11+ with pip
- A Firebase project with:
  - **Firebase Authentication** enabled (Google + Email Link sign-in)
  - **Cloud Firestore** in Native mode
  - A **service account key** JSON file

### 1. Clone & install dependencies

```bash
# Frontend
npm install

# Backend
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows PowerShell
pip install -r requirements.txt
```

### 2. Configure environment

**Frontend** – copy `.env.example` to `.env` and fill in your Firebase web app config:
```env
VITE_FIREBASE_API_KEY=AIz...
VITE_FIREBASE_AUTH_DOMAIN=project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=project-id
VITE_FIREBASE_STORAGE_BUCKET=project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123456789:web:abc123
```

**Backend** – copy `backend/.env.example` to `backend/.env`:
```env
STUDENT_REPOSITORY=firestore     # or "local" for offline JSON file storage
FIRESTORE_PROJECT_ID=project-id
ADMIN_EMAILS=admin@example.com   # comma-separated
GOOGLE_APPLICATION_CREDENTIALS=app/servicekey.json
```

Place your Firebase service account key at `backend/app/servicekey.json`.

### 3. Run

```bash
# Terminal 1 – Backend (port 8000)
npm run api

# Terminal 2 – Frontend (port 5173)
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api` requests to the FastAPI backend automatically.

---

## Project Structure

```
NXThighschool/
├── index.html                     # Vite HTML entry
├── package.json                   # Node dependencies & scripts
├── vite.config.ts                 # React plugin + /api proxy → :8000
├── .env.example                   # Frontend Firebase env template
├── src/                           # React SPA
│   ├── main.tsx                   # Entry – renders <App />
│   ├── App.tsx                    # ~1,800 lines – entire UI
│   ├── App.css                    # Global styles (cartoon-brutalist + teal theme)
│   ├── firebase.ts                # Firebase SDK init (env-driven)
│   └── assets/                    # Logos and static images
├── backend/
│   ├── requirements.txt           # fastapi, firebase-admin, uvicorn, etc.
│   ├── app/
│   │   ├── main.py                # FastAPI app: CORS, router mounts, /health
│   │   ├── core/config.py         # Pydantic Settings from .env
│   │   ├── db/
│   │   │   ├── firebase.py        # Firebase Admin init + verify_id_token()
│   │   │   └── firestore.py       # Firestore client singleton
│   │   ├── auth/                  # Auth router + CurrentUser model
│   │   ├── students/              # Student CRUD (local or Firestore repo)
│   │   ├── applications/          # Admissions lifecycle
│   │   ├── school/                # Staff, Subjects, Classes, Marks, Timetable
│   │   └── portal/                # Student self-service portal endpoint
│   └── data/students.json         # Local JSON store (when STUDENT_REPOSITORY=local)
└── public/                        # Static assets (favicon, icons)
```

---

## Authentication Flow

1. **Frontend** uses the Firebase Web SDK for sign-in (Google popup or email link).
2. After sign-in, the frontend obtains a Firebase ID token via `user.getIdToken()`.
3. The ID token is sent in the `Authorization: Bearer <token>` header with every API request.
4. The **backend** verifies the token using Firebase Admin SDK (`verify_id_token()`).
5. The backend resolves the authenticated user's email against the Firestore `staff` collection to determine role (`admin` or `teacher`).
6. If the email is not in the staff collection, the user gets a **403 Forbidden**.

**Public routes** (no auth required):
- `POST /api/applications` – submit a new application
- `GET /api/portal/students/{student_number}` – student self-service portal

---

## API Reference

All endpoints are prefixed with `/api`. Authenticated routes require `Authorization: Bearer <Firebase ID token>`.

### System

| Method | Path       | Auth | Description              |
|--------|------------|------|--------------------------|
| GET    | `/health`  | No   | Returns `{"status":"ok"}` |

### Auth

| Method | Path              | Auth     | Description                          |
|--------|-------------------|----------|--------------------------------------|
| GET    | `/auth/me`        | Required | Returns current user `{id, email}`   |
| POST   | `/auth/logout`    | Required | Acknowledges logout (204 No Content) |

### Students

| Method | Path                   | Auth            | Description                     |
|--------|------------------------|-----------------|---------------------------------|
| POST   | `/students`            | Admin           | Create student (201)            |
| GET    | `/students`            | Staff           | List students (default 50)      |
| GET    | `/students/{id}`       | Staff           | Get student by ID               |
| PATCH  | `/students/{id}`       | Admin           | Update student fields           |
| DELETE | `/students/{id}`       | Admin           | Delete student (204)            |

**Student payload** (POST):
```json
{
  "student_number": "S2024001",
  "first_name": "Thabo",
  "last_name": "Mokoena",
  "date_of_birth": "2010-03-15",
  "gender": "male",
  "grade": "8",
  "class_name": "8A",
  "address": "123 Vilakazi St, Soweto",
  "guardian": {
    "full_name": "Grace Mokoena",
    "relationship": "Mother",
    "phone": "+27 82 123 4567",
    "email": "grace@example.com"
  },
  "status": "active"
}
```

PATCH accepts the same fields, all optional. Only provided fields are updated.

### Applications (Admissions)

| Method | Path                              | Auth     | Description                                 |
|--------|-----------------------------------|----------|---------------------------------------------|
| POST   | `/applications`                   | No       | Submit application (public)                 |
| GET    | `/applications`                   | Admin    | List all applications                       |
| GET    | `/applications/me`                | Required | List applications by authenticated email    |
| POST   | `/applications/{id}/accept`       | Admin    | Accept & auto-create student                |
| POST   | `/applications/{id}/decline`      | Admin    | Decline with reason                         |

**POST payload** includes a `certificate` object with `file_name`, `content_type`, and `data_url` (base64 data URL, max ~900KB).

**Accept payload**:
```json
{
  "class_name": "8A",
  "payment_expected": 12000,
  "commencement_date": "2025-01-15"
}
```

**Decline payload**: `{"reason": "Incomplete application"}`

When an application is accepted, a student record is automatically created from the application data.

### School Setup (Admin)

#### Staff

| Method | Path               | Auth  | Description              |
|--------|--------------------|-------|--------------------------|
| GET    | `/school/me`       | Staff | Get own staff profile    |
| POST   | `/school/staff`    | Admin | Register staff member    |
| GET    | `/school/staff`    | Admin | List all staff           |

**Staff payload**:
```json
{
  "email": "teacher@school.co.za",
  "full_name": "Jane Dlamini",
  "role": "teacher",
  "phone": "+27 83 000 1111",
  "assignments": [
    {"subject_id": "MATHEMATICS", "grade": "10", "class_name": "10A"}
  ]
}
```

`role` is `"admin"` or `"teacher"`. Teachers require `assignments` to record marks.

#### Subjects

| Method | Path                 | Auth  | Description         |
|--------|----------------------|-------|---------------------|
| POST   | `/school/subjects`   | Admin | Create subject      |
| GET    | `/school/subjects`   | Staff | List subjects       |

**Subject payload**:
```json
{
  "subject_id": "MATHEMATICS",
  "name": "Mathematics",
  "grades": ["8", "9", "10", "11", "12"]
}
```

#### Classes

| Method | Path                | Auth  | Description                |
|--------|---------------------|-------|----------------------------|
| POST   | `/school/classes`   | Admin | Create class (max 10 subs) |
| GET    | `/school/classes`   | Staff | List classes               |
| GET    | `/school/timetable` | Staff | Auto-generated timetable   |

**Class payload**:
```json
{
  "class_id": "10A",
  "grade": "10",
  "name": "10A",
  "class_teacher_email": "teacher@school.co.za",
  "subject_ids": ["MATHEMATICS", "ENGLISH", "LIFE_SCIENCES"]
}
```

The timetable is auto-generated across Monday–Friday, 08:00–16:00 with 40-minute lessons and breaks at 10:40–11:00 and 13:00–14:00.

#### Marks

| Method | Path             | Auth    | Description                              |
|--------|------------------|---------|------------------------------------------|
| POST   | `/school/marks`  | Teacher | Record a mark (only for assigned subjects)|
| GET    | `/school/marks`  | Staff   | List marks (filtered by teacher assignments)|

**Mark payload**:
```json
{
  "student_number": "S2024001",
  "subject_id": "MATHEMATICS",
  "grade": "10",
  "class_name": "10A",
  "assessment_type": "monthly_test",
  "assessment_name": "March Monthly Test",
  "score": 78,
  "max_score": 100
}
```

`assessment_type`: `monthly_test`, `winter_exam`, `december_report`, or `other`.

### Student Portal (Public)

| Method | Path                                  | Auth | Description                        |
|--------|---------------------------------------|------|------------------------------------|
| GET    | `/portal/students/{student_number}`   | No   | Student dashboard data             |

Returns:
```json
{
  "student": { /* full student record */ },
  "acceptance": { /* accepted application, if any */ },
  "timetable": [ /* filtered timetable for student's class */ ]
}
```

---

## Backend Configuration Reference

| Environment Variable              | Default                | Description                                        |
|-----------------------------------|------------------------|----------------------------------------------------|
| `STUDENT_REPOSITORY`              | `firestore`            | `firestore` or `local` (JSON file)                 |
| `LOCAL_STUDENTS_PATH`             | `data/students.json`   | Path for local JSON storage                        |
| `FIRESTORE_PROJECT_ID`            | (empty)                | Firebase project ID                                |
| `FIRESTORE_STUDENTS_COLLECTION`   | `students`             | Firestore collection name for students             |
| `FIRESTORE_APPLICATIONS_COLLECTION` | `applications`       | Firestore collection for applications              |
| `FIRESTORE_STAFF_COLLECTION`      | `staff`                | Firestore collection for staff                     |
| `FIRESTORE_CLASSES_COLLECTION`    | `classes`              | Firestore collection for classes                   |
| `FIRESTORE_SUBJECTS_COLLECTION`   | `subjects`             | Firestore collection for subjects                  |
| `FIRESTORE_MARKS_COLLECTION`      | `marks`                | Firestore collection for marks                     |
| `ADMIN_EMAILS`                    | (empty)                | Comma-separated admin emails (reserved, not enforced) |
| `GOOGLE_APPLICATION_CREDENTIALS`  | `app/servicekey.json`  | Path to Firebase service account key               |

---

## Role-Based Access

| Action                         | Public | Student Portal* | Teacher | Admin |
|--------------------------------|--------|-----------------|---------|-------|
| Submit application             | ✅     | –               | –       | –     |
| View own portal                | ✅     | ✅              | –       | –     |
| View own staff profile         | –      | –               | ✅      | ✅    |
| View students                  | –      | –               | ✅      | ✅    |
| Create/edit/delete students    | –      | –               | –       | ✅    |
| View applications              | –      | Own only         | –       | ✅    |
| Accept/decline applications    | –      | –               | –       | ✅    |
| Manage staff                   | –      | –               | –       | ✅    |
| Manage subjects                | –      | –               | –       | ✅    |
| Manage classes                 | –      | –               | –       | ✅    |
| View timetable                 | –      | Own class        | ✅      | ✅    |
| Add marks                      | –      | –               | ✅**    | –     |
| View all marks                 | –      | –               | –       | ✅    |

*Student portal: no Firebase auth – uses student number lookup.
**Teachers can only add marks for subjects, grades, and classes in their teaching assignments.

---

## Frontend Module Guide

The UI is a single-page application with a sidebar navigation. Modules shown depend on the authenticated user's role.

### Admin sees:
- **Students** – roster table, student editor form, delete
- **Dashboard** – per-student academic progress, payment summary, timetable, downloadable reports
- **Admissions** – application list, review, accept/decline with placement details
- **Setup** – staff, subjects, classes, and timetable management
- **Marks** – view all marks (read-only for admins)

### Teacher sees:
- **Dashboard** – same as admin
- **Marks** – add marks form + view marks for assigned subjects only

### Public (unauthenticated):
- **Student portal** – enter student number → view dashboard
- **Apply for admission** – fill application form, upload certificate, submit
- **Sign in** – Google or email link

---

## Development Notes

### Scripts (root package.json)

| Command         | Description                              |
|-----------------|------------------------------------------|
| `npm run api`   | Start FastAPI backend on port 8000       |
| `npm run dev`   | Start Vite dev server on port 5173       |
| `npm run build` | TypeScript check + Vite production build |
| `npm run lint`  | ESLint                                   |
| `npm run preview` | Preview production build              |

### Local vs Firestore Storage

Set `STUDENT_REPOSITORY=local` in `backend/.env` to use a local JSON file (`backend/data/students.json`) instead of Firestore. Useful for offline development. Note: the local repo only supports students – all other collections (staff, subjects, classes, marks, applications) require Firestore.

### CORS

The backend allows origins `http://localhost:5173` and `http://127.0.0.1:5173`. For production, update `allow_origins` in `backend/app/main.py`.

### API Docs

When the backend is running, interactive API docs are available at:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

### Firebase Setup Checklist

1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Authentication** → Sign-in providers: Google + Email Link
3. Create a **Cloud Firestore** database (Native mode)
4. Generate a **service account key** (Project Settings → Service Accounts → Generate new private key)
5. Save the key as `backend/app/servicekey.json`
6. Copy the web app Firebase config to `.env` (Project Settings → General → Web app)
7. Enable the **Cloud Firestore API** in Google Cloud Console if not already active

---

## Technologies

| Layer      | Technology                                    |
|------------|-----------------------------------------------|
| Frontend   | React 19, TypeScript 6, Vite 8, Firebase SDK 12 |
| Backend    | Python 3.11+, FastAPI, Pydantic v2, Uvicorn   |
| Database   | Google Firestore (Native mode)                |
| Auth       | Firebase Authentication (ID token verification)|
| Admin SDK  | firebase-admin (Python)                       |
| Styling    | CSS (cartoon-brutalist with teal/green theme) |
