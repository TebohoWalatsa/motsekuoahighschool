# NXThighschool Architecture Diagram

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           NXThighschool System                               │
│                      (Motsekuoa High School Management)                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

## High-Level Architecture

```
┌──────────────────┐         ┌──────────────────┐         ┌──────────────────┐
│   Frontend       │         │   Backend        │         │   External       │
│   (React 19)     │         │   (FastAPI)      │         │   Services       │
└──────────────────┘         └──────────────────┘         └──────────────────┘
         │                             │                            │
         │ HTTP/REST API               │                            │
         │ (Vite Proxy)                │                            │
         └─────────────┬───────────────┘                            │
                       │                                            │
                       ▼                                            │
         ┌──────────────────────────────┐                           │
         │    Firebase Authentication   │◄──────────────────────────┘
         │    (Google + Email Link)     │
         └──────────────────────────────┘
                       │
                       │ ID Token Verification
                       │
                       ▼
         ┌──────────────────────────────┐
         │    Google Firestore          │
         │    (Cloud Database)          │
         └──────────────────────────────┘
```

## Frontend Architecture

```
src/
├── main.tsx                    # Entry point - renders <App />
├── App.tsx                     # Main UI component (~1,800 lines)
│   ├── Authentication State    # Firebase Auth integration
│   ├── Role-Based Navigation   # Admin vs Teacher views
│   ├── Module Views            # Records, Dashboard, Admissions, Setup, Marks
│   └── API Client              # Fetch wrapper with Bearer token
├── App.css                     # Global styles (cartoon-brutalist theme)
├── firebase.ts                 # Firebase SDK initialization
└── assets/                     # Static images (logos)
```

### Frontend Data Flow

```
User Action → App.tsx Component → API Call (with Bearer token) → Backend Response
     │                │                      │                        │
     │                │                      ▼                        │
     │                │            Firebase ID Token Verification     │
     │                │                      │                        │
     │                │                      ▼                        │
     │                │            Firestore Data Access               │
     │                │                      │                        │
     │                │                      ▼                        │
     │                │            Role-Based Authorization            │
     │                │                      │                        │
     │                └──────────────────────┼────────────────────────┘
     │                                   │
     ▼                                   ▼
UI Update ← State Management ← JSON Response
```

## Backend Architecture

```
backend/app/
├── main.py                      # FastAPI app entry point
│   ├── CORS Middleware         # Allow localhost:5173
│   ├── Router Mounts           # /api prefix for all routes
│   └── Health Check            # /health endpoint
│
├── core/
│   └── config.py               # Pydantic Settings from .env
│       ├── Repository Config   # local vs firestore
│       ├── Collection Names     # Firestore collections
│       └── Admin Emails        # Admin whitelist
│
├── db/
│   ├── firebase.py             # Firebase Admin SDK
│   │   ├── get_firebase_app()  # Initialize Firebase app
│   │   ├── verify_id_token()   # Auth token verification
│   │   ├── ensure_auth_user()  # User provisioning
│   │   └── delete_auth_user()  # User deletion
│   │
│   └── firestore.py            # Firestore Client
│       └── get_firestore_client() # Singleton Firestore client
│
├── auth/                       # Authentication Module
│   ├── models.py               # CurrentUser model
│   ├── repository.py           # Auth logic & role resolution
│   └── router.py               # /auth/* endpoints
│
├── students/                   # Student Management
│   ├── models.py               # Student, Guardian, StudentForm
│   ├── repository.py           # CRUD operations (local/Firestore)
│   └── router.py               # /students/* endpoints
│
├── applications/               # Admissions Module
│   ├── models.py               # Application, Certificate
│   ├── repository.py           # Application lifecycle
│   └── router.py               # /applications/* endpoints
│
├── school/                     # School Setup Module
│   ├── models.py               # Staff, Subject, Class, Mark, Timetable
│   ├── permissions.py          # Teacher assignment validation
│   ├── repository.py           # School data operations
│   └── router.py               # /school/* endpoints
│
└── portal/                     # Student Self-Service Portal
    └── router.py               # /portal/* public endpoints
```

## Backend Request Flow

```
HTTP Request
     │
     ▼
┌──────────────────┐
│   FastAPI App    │
│   (main.py)      │
└──────────────────┘
     │
     ├─► /health → Health Check (no auth)
     │
     ├─► /api/auth/* → Auth Router
     │       │
     │       ├─► GET /auth/me → Current user info
     │       └─► POST /auth/logout → Logout acknowledgment
     │
     ├─► /api/students/* → Students Router
     │       │
     │       ├─► POST /students → Create (Admin only)
     │       ├─► GET /students → List (Staff)
     │       ├─► GET /students/{id} → Get (Staff)
     │       ├─► PATCH /students/{id} → Update (Admin)
     │       └─► DELETE /students/{id} → Delete (Admin)
     │
     ├─► /api/applications/* → Applications Router
     │       │
     │       ├─► POST /applications → Submit (Public)
     │       ├─► GET /applications → List (Admin)
     │       ├─► GET /applications/me → Own apps (Auth)
     │       ├─► POST /applications/{id}/accept → Accept (Admin)
     │       └─► POST /applications/{id}/decline → Decline (Admin)
     │
     ├─► /api/school/* → School Router
     │       │
     │       ├─► GET /school/me → Staff profile (Staff)
     │       ├─► POST /school/staff → Register staff (Admin)
     │       ├─► GET /school/staff → List staff (Admin)
     │       ├─► POST /school/subjects → Create subject (Admin)
     │       ├─► GET /school/subjects → List subjects (Staff)
     │       ├─► POST /school/classes → Create class (Admin)
     │       ├─► GET /school/classes → List classes (Staff)
     │       ├─► GET /school/timetable → Auto-generated timetable (Staff)
     │       ├─► POST /school/marks → Record mark (Teacher)
     │       └─► GET /school/marks → List marks (Staff)
     │
     └─► /api/portal/* → Portal Router
             │
             └─► GET /portal/students/{number} → Student dashboard (Public)
```

## Authentication & Authorization Flow

```
┌──────────────┐
│   Frontend   │
└──────────────┘
        │
        │ 1. User signs in (Google popup or email link)
        │    Firebase Web SDK
        │
        ▼
┌──────────────┐
│ Firebase Auth│
│   (Web SDK)  │
└──────────────┘
        │
        │ 2. Get ID token: user.getIdToken()
        │
        ▼
┌──────────────┐
│   Frontend   │
└──────────────┘
        │
        │ 3. API Request with Authorization: Bearer <token>
        │
        ▼
┌──────────────┐
│  FastAPI     │
│  Backend     │
└──────────────┘
        │
        │ 4. verify_id_token() via Firebase Admin SDK
        │
        ▼
┌──────────────┐
│ Firebase Auth│
│  (Admin SDK) │
└──────────────┘
        │
        │ 5. Token validated, returns user email
        │
        ▼
┌──────────────┐
│  FastAPI     │
│  Backend     │
└──────────────┘
        │
        │ 6. Lookup email in Firestore 'staff' collection
        │    Determine role: 'admin' or 'teacher'
        │
        ▼
┌──────────────┐
│  Firestore   │
│  'staff'     │
└──────────────┘
        │
        │ 7. Return role or 403 Forbidden
        │
        ▼
┌──────────────┐
│  FastAPI     │
│  Backend     │
└──────────────┘
        │
        │ 8. Role-based access control check
        │    - Admin: Full access
        │    - Teacher: Limited to assigned subjects
        │
        ▼
┌──────────────┐
│  Business    │
│  Logic       │
└──────────────┘
        │
        │ 9. Execute operation (CRUD, etc.)
        │
        ▼
┌──────────────┐
│  Firestore   │
│  Data Store  │
└──────────────┘
        │
        │ 10. Return result
        │
        ▼
┌──────────────┐
│   Frontend   │
└──────────────┘
```

## Database Schema (Firestore Collections)

```
┌─────────────────────────────────────────────────────────────────┐
│                      Firestore Collections                      │
└─────────────────────────────────────────────────────────────────┘

students/
├── {student_id}
│   ├── student_number: "S2024001"
│   ├── first_name: "Thabo"
│   ├── last_name: "Mokoena"
│   ├── date_of_birth: "2010-03-15"
│   ├── gender: "male"
│   ├── grade: "8"
│   ├── class_name: "8A"
│   ├── address: "123 Vilakazi St, Soweto"
│   ├── guardian: {full_name, relationship, phone, email}
│   ├── status: "active"
│   ├── created_at: timestamp
│   └── updated_at: timestamp

applications/
├── {application_id}
│   ├── student_number: "S2024001"
│   ├── first_name: "Thabo"
│   ├── last_name: "Mokoena"
│   ├── date_of_birth: "2010-03-15"
│   ├── gender: "male"
│   ├── grade: "8"
│   ├── address: "123 Vilakazi St, Soweto"
│   ├── guardian: {full_name, relationship, phone, email}
│   ├── certificate: {file_name, content_type, data_url}
│   ├── status: "pending" | "accepted" | "declined"
│   ├── submitted_at: timestamp
│   ├── reviewed_at: timestamp (optional)
│   ├── reviewed_by: email (optional)
│   ├── acceptance: {class_name, payment_expected, commencement_date} (optional)
│   └── decline_reason: string (optional)

staff/
├── {staff_id}
│   ├── email: "teacher@school.co.za"
│   ├── full_name: "Jane Dlamini"
│   ├── role: "admin" | "teacher"
│   ├── phone: "+27 83 000 1111"
│   └── assignments: [{subject_id, grade, class_name}] (teachers only)

subjects/
├── {subject_id}
│   ├── subject_id: "MATHEMATICS"
│   ├── name: "Mathematics"
│   └── grades: ["8", "9", "10", "11", "12"]

classes/
├── {class_id}
│   ├── class_id: "10A"
│   ├── grade: "10"
│   ├── name: "10A"
│   ├── class_teacher_email: "teacher@school.co.za"
│   └── subject_ids: ["MATHEMATICS", "ENGLISH", "LIFE_SCIENCES"]

marks/
├── {mark_id}
│   ├── student_number: "S2024001"
│   ├── subject_id: "MATHEMATICS"
│   ├── grade: "10"
│   ├── class_name: "10A"
│   ├── assessment_type: "monthly_test" | "winter_exam" | "december_report" | "other"
│   ├── assessment_name: "March Monthly Test"
│   ├── score: 78
│   ├── max_score: 100
│   └── recorded_at: timestamp
```

## Role-Based Access Control Matrix

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Access Control Matrix                              │
└─────────────────────────────────────────────────────────────────────────────┘

Action                    │ Public │ Student │ Teacher │ Admin
──────────────────────────┼────────┼─────────┼─────────┼────────
Submit Application        │   ✅   │    -    │    -    │   -
View Own Portal           │   ✅   │   ✅    │    -    │   -
Sign In                   │   ✅   │    -    │    -    │   -
View Staff Profile        │   -    │    -    │   ✅    │   ✅
View Students             │   -    │    -    │   ✅    │   ✅
Create Student            │   -    │    -    │    -    │   ✅
Edit Student              │   -    │    -    │    -    │   ✅
Delete Student            │   -    │    -    │    -    │   ✅
View Applications         │   -    │   Own    │    -    │   ✅
Accept Application        │   -    │    -    │    -    │   ✅
Decline Application       │   -    │    -    │    -    │   ✅
Register Staff            │   -    │    -    │    -    │   ✅
Manage Subjects           │   -    │    -    │    -    │   ✅
Manage Classes            │   -    │    -    │    -    │   ✅
View Timetable            │   -    │   Own    │   ✅    │   ✅
Add Marks                 │   -    │    -    │   ✅*   │   -
View All Marks            │   -    │    -    │    -    │   ✅

* Teachers can only add marks for subjects in their assignments
```

## Technology Stack

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Technology Stack                                   │
└─────────────────────────────────────────────────────────────────────────────┘

Frontend:
├── React 19.2.6              # UI library
├── TypeScript 6.0.2           # Type safety
├── Vite 8.0.12               # Build tool & dev server
├── Firebase SDK 12.14.0       # Authentication
└── CSS (custom)              # Cartoon-brutalist styling

Backend:
├── Python 3.11+              # Runtime
├── FastAPI                   # Web framework
├── Pydantic v2               # Data validation
├── Uvicorn                   # ASGI server
├── firebase-admin            # Firebase Admin SDK
├── google-cloud-firestore    # Firestore client
└── email-validator           # Email validation

Infrastructure:
├── Firebase Authentication    # User authentication
├── Google Firestore          # NoSQL database
└── CORS (localhost:5173)     # Development CORS policy
```

## Development Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Development Workflow                               │
└─────────────────────────────────────────────────────────────────────────────┘

1. Environment Setup
   ├── Frontend: .env (VITE_FIREBASE_* variables)
   └── Backend: backend/.env (FIRESTORE_*, GOOGLE_APPLICATION_CREDENTIALS)

2. Start Development Servers
   ├── Terminal 1: npm run api (FastAPI on :8000)
   └── Terminal 2: npm run dev (Vite on :5173)

3. API Proxy Configuration
   └── vite.config.ts proxies /api → http://localhost:8000

4. Interactive API Documentation
   ├── Swagger UI: http://localhost:8000/docs
   └── ReDoc: http://localhost:8000/redoc

5. Build for Production
   └── npm run build (TypeScript check + Vite build)
```

## Key Design Patterns

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Design Patterns                                    │
└─────────────────────────────────────────────────────────────────────────────┘

1. Repository Pattern
   ├── Separate business logic from data access
   ├── students/repository.py supports both local JSON and Firestore
   └── Each module has models, repository, and router

2. Dependency Injection
   ├── get_settings() - Cached settings singleton
   ├── get_firestore_client() - Cached Firestore client
   └── get_firebase_app() - Cached Firebase app

3. Role-Based Access Control
   ├── Firebase ID token verification
   ├── Firestore staff collection for role resolution
   └── Permission checks in repository layer

4. API Router Organization
   ├── Each module has its own router
   ├── Mounted with /api prefix in main.py
   └── Consistent endpoint naming conventions

5. Environment-Based Configuration
   ├── Pydantic Settings for type-safe config
   ├── Support for local vs Firestore storage
   └── Flexible collection naming
```

## Data Flow Examples

### Student Creation Flow (Admin)

```
Admin UI → POST /api/students
    │
    ├─► Bearer token in Authorization header
    │
    ├─► verify_id_token() → Firebase Admin
    │
    ├─► Lookup email in staff collection → role: admin
    │
    ├─► students/repository.create_student()
    │
    ├─► STUDENT_REPOSITORY=firestore → Firestore write
    │
    └─► Return 201 Created with student data
```

### Mark Recording Flow (Teacher)

```
Teacher UI → POST /api/school/marks
    │
    ├─► Bearer token in Authorization header
    │
    ├─► verify_id_token() → Firebase Admin
    │
    ├─► Lookup email in staff collection → role: teacher
    │
    ├─► Check teacher assignments for subject/grade/class
    │
    ├─► school/repository.create_mark()
    │
    ├─► Firestore write to marks collection
    │
    └─► Return 201 Created with mark data
```

### Application Submission Flow (Public)

```
Public UI → POST /api/applications
    │
    ├─► No authentication required
    │
    ├─► applications/repository.create_application()
    │
    ├─► Firestore write to applications collection
    │
    ├─► Base64 certificate data stored
    │
    └─► Return 201 Created with application ID
```

## Security Considerations

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Security Considerations                            │
└─────────────────────────────────────────────────────────────────────────────┘

1. Authentication
   ├── Firebase ID tokens for all protected routes
   ├── Token verification via Firebase Admin SDK
   └── Short-lived tokens with automatic refresh

2. Authorization
   ├── Role-based access control (admin/teacher)
   ├── Teacher assignment validation for marks
   └── Staff collection as source of truth for roles

3. Data Protection
   ├── Firebase service account key stored securely
   ├── Environment variables for sensitive config
   └── CORS restricted to localhost in development

4. Public Routes
   ├── Application submission (no auth)
   ├── Student portal (student number lookup)
   └── Health check endpoint
```
