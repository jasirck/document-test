import pypandoc
# 🏦 RaisonBerg IMS — Full Documentation

## Table of Contents
- Overview
- Features
- Architecture & Tech Stack
- Quick Start
    - Prerequisites
    - Local development (backend)
    - Local development (frontend)
- Configuration
- Database setup & migrations
- API Reference (summary)
    - Authentication
    - Investors
    - Investments
    - Documents
    - Reports
- Data models (summary)
- Authentication & Security
- Frontend structure & conventions
- File storage & document management
- Deployment
    - cPanel (summary)
    - Production tips
- Testing & Quality
- Contributing
- Security & responsible disclosure
- License
- Changelog

---

## Overview
RaisonBerg IMS is an Investment Management System built with a FastAPI backend and a React (TypeScript) frontend. It supports Investor onboarding, investment tracking, document management, reporting, and role-based access (Admin, SuperAdmin, Investor). The platform emphasizes secure APIs, scalable architecture, and a responsive UI.

---

## Features
- JWT authentication with access + refresh tokens
- Role-based access control (Admin / Manager / Investor)
- Investor CRUD with pagination and search
- Investment CRUD, performance metrics, ROI calculations
- Document upload/download (PDF, Excel, images)
- report generation (PDF)
- Real-time-ish dashboard metrics via efficient queries
- Pydantic validation and typed APIs
- Frontend: React + TypeScript + TailwindCSS, React Query for data fetching

---

## Architecture & Tech Stack
- Frontend: React (TypeScript), TailwindCSS, React Query, Axios
- Backend: FastAPI, SQLAlchemy (async), Pydantic
- Database: MySQL
- Auth: JWT (access & refresh)
- Storage: local filesystem or S3-compatible storage (pluggable)
- Deployment: cPanel (frontend + backend)
- VCS: Git / GitHub

---

## Quick Start

### Prerequisites
- Python 3.10+
- Node.js 18+
- MySQL server

### Backend — Local development
1. Create virtualenv and install:
     - python -m venv .venv  
     - source .venv/bin/activate  
     - pip install -r requirements.txt
2. Copy `.env.example` to `.env` and update DB and JWT settings.
3. Run migrations (example with Alembic):  
     - alembic upgrade head
4. Start dev server:  
     - uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

### Frontend — Local development
1. cd admin and investor  
2. npm install  
3. cp .env.example .env and set `REACT_APP_API_URL`  
4. npm start

---

## Configuration (important env vars)
- DATABASE_URL (e.g. mysql+aiomysql://user:pass@host/db)
- SECRET_KEY (JWT signing key)
- ACCESS_TOKEN_EXPIRE_MINUTES
- REFRESH_TOKEN_EXPIRE_DAYS
- FILES_STORAGE_PATH (or S3_* variables if using S3)
- SMTP_* for email (optional)

Store secrets securely (env vars, vaults).

---

## Database setup & migrations
- Models defined with SQLAlchemy (async).
- Use Alembic for migrations:
    - alembic revision --autogenerate -m "desc"
    - alembic upgrade head
- Seed scripts: add admin user, sample data (optional).

# 📘 API Reference — RaisonBerg Investment Management System

All endpoints return **JSON** and follow REST conventions.  
State-changing endpoints require authentication and RBAC (Role-Based Access Control).

**Base URL:** `/api/v1`

---

## 🔐 Authentication (`/auth`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/auth/login` | Authenticate user and return access & refresh tokens |
| `POST` | `/auth/refresh` | Refresh access token using valid refresh token |
| `POST` | `/auth/registration` | Register a new user (SuperAdmin/Admin only) |
| `PATCH` | `/auth/change-password/{login_id}` | Change password (Investor/Admin authenticated) |

**Auth Header:**  
`Authorization: Bearer <access_token>`

---

## 🧭 Country (`/countries`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `GET` | `/countries` | List all countries |
| `GET` | `/countries/{country_id}` | Retrieve a country by ID |
| `POST` | `/countries` | Create a new country *(SuperAdmin only)* |
| `PATCH` | `/countries/{country_id}` | Update existing country *(SuperAdmin only)* |
| `DELETE` | `/countries/{country_id}` | Delete a country *(SuperAdmin only)* |

---

## 🌍 Area (`/areas`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `GET` | `/areas` | List all areas |
| `GET` | `/areas/{area_id}` | Get area by ID |
| `POST` | `/areas` | Create a new area |
| `PATCH` | `/areas/{area_id}` | Update area details |
| `DELETE` | `/areas/{area_id}` | Delete area by ID |

---

## 📊 Dashboard (`/dashboard`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `GET` | `/dashboard/kpis` | Retrieve dashboard KPIs (total investors, capital, etc.) |
| `GET` | `/dashboard/capital-growth?timeframe=last_month` | Get capital growth chart data *(supports: `all_time`, `last_year`, `last_month`)* |
| `GET` | `/dashboard/investment-status` | Get investment status distribution |
| `GET` | `/dashboard/recent-activity` | Fetch recent activity feed |
| `GET` | `/dashboard/investments-by-staff` | Get investments count per staff member |

---

## 📄 Documents (`/documents`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `GET` | `/documents` | List all documents (Admin only) |
| `GET` | `/documents/user/{user_id}` | List all documents for a user (Investor only) |
| `GET` | `/documents/categories` | Get list of available document categories |
| `GET` | `/documents/types` | Get list of available document types |
| `GET` | `/documents/{document_id}` | Retrieve document by ID |
| `POST` | `/documents` | Create new document record |
| `PATCH` | `/documents/{document_id}` | Update existing document metadata |
| `DELETE` | `/documents/{document_id}` | Delete document record |
| `POST` | `/documents/download-multiple` | Download multiple documents as ZIP |
| `GET` | `/documents/download?fileName=<file>` | Download a single document file |
| `GET` | `/documents/view?fileName=<file>` | Mark document as viewed (no content returned) |

---

## 📁 File Uploads (`/files`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/files` | Upload a new file (multipart/form-data) |
| `GET` | `/files` | List all uploaded files |
| `GET` | `/files/{file_id}` | Retrieve file metadata |
| `PATCH` | `/files/{file_id}` | Update file metadata |
| `DELETE` | `/files/{file_id}` | Delete file record |
| `GET` | `/files/view/{file_name}` | Stream a file by name (download/view) |

**Note:** Files larger than **5MB** will be rejected (`HTTP 413`).

---

## 💼 Investment History (`/investment-history`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/investment-history` | Create a new investment history record *(Admin only)* |
| `GET` | `/investment-history` | List all investment history records |
| `GET` | `/investment-history/{history_id}` | Retrieve a single investment history entry |
| `PATCH` | `/investment-history/{history_id}` | Update an investment history entry *(if implemented)* |
| `DELETE` | `/investment-history/{history_id}` | Delete investment history *(if implemented)* |

---

## 🧑‍💼 Admin Investment Permissions (`/investment-permissions`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/investment-permissions` | Bulk update investment permissions for admins *(SuperAdmin only)* |
| `GET` | `/investment-permissions/{investment_id}` | List permissions for an investment |
| `DELETE` | `/investment-permissions/{permission_id}` | Delete a specific investment permission |

---

## 👥 Admin Investor Permissions (`/investor-permissions`)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/investor-permissions` | Bulk update investor permissions for admins *(SuperAdmin only)* |
| `GET` | `/investor-permissions/{investor_id}` | List permissions for an investor |
| `DELETE` | `/investor-permissions/{permission_id}` | Delete a specific investor permission |

---

## ⚙️ Other Registered Routers

| Router | Prefix | Purpose |
|--------|---------|----------|
| `/roles` | Role management (Admin access control) |
| `/user-detail` | User profile CRUD and linked info |
| `/states`, `/places` | Location management hierarchy |
| `/investments` | Investment CRUD and management APIs |
| `/investors` | Investor CRUD APIs |
| `/activity` | Audit & system activity tracking |
| `/chat` | Real-time admin–investor chat service |

---

## 🔒 Authentication & Headers

All protected routes require an access token.


---

## 📄 Pagination, Filtering, and Sorting

Many list endpoints support pagination and filtering via query parameters:

| Parameter | Example | Description |
|------------|----------|-------------|
| `page` | `?page=1` | Page number |
| `size` | `?size=10` | Number of items per page |
| `sort` | `?sort=-created_at` | Sort by field (prefix with `-` for descending) |
| `filter` | `?status=active` | Filter by column values |

---

## ⚠️ Error Responses

| Code | Description |
|------|-------------|
| `400` | Bad Request – validation or missing fields |
| `401` | Unauthorized – invalid or expired token |
| `403` | Forbidden – insufficient role permissions |
| `404` | Resource not found |
| `413` | File too large |
| `500` | Internal server error |

---

## 📘 Example Authentication Flow

# 1️⃣ Login to get tokens
POST /auth/login
{
  "username": "admin",
  "password": "secret"
}

# 2️⃣ Use the access token
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6...

# 3️⃣ Refresh access token when expired
POST /auth/refresh
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR..."
}

## 🧱 Data Models (Summary)

This section provides a high-level overview of all major database models used in the **RaisonBerg IMS (Investment Management System)**.  
The system follows an **SQLAlchemy ORM structure** with proper foreign key constraints, relationships, and cascade rules.

---

### 🔑 Core Entities

#### **Role**
- `id` — Primary Key  
- `name` — Role name (e.g., Admin, Investor, Staff)  

#### **Login**
- `id` — Primary Key  
- `username` — Unique username for authentication  
- `password_hash` — Encrypted password  
- `is_active` — Boolean flag for account status  
- `role_id` — FK → `Role.id`  

**Relationships:**
- One-to-One → `UserDetail`
- One-to-Many → `Investment` (as investor or staff)
- One-to-Many → `Activity`
- One-to-Many → `Document`

---

### 👤 User Details

#### **UserDetail**
- `id` — Primary Key  
- `login_id` — FK → `Login.id` (Unique, One-to-One)  
- `first_name`, `middle_name`, `last_name` — Personal details  
- `contact_1`, `contact_2` — Contact numbers  
- `email` — Unique email  
- `address` — Address text  
- `area_id` — FK → `Area.id`  
- `photo_id` — FK → `File.id` (Optional profile photo)

**Relationships:**
- Belongs to `Login`
- Linked to geographical hierarchy through `Area`
- Optionally linked to a profile `File`

---

### 🌍 Location Hierarchy

#### **Country**
- `id` — Primary Key  
- `name` — Country name (unique)

#### **State**
- `id` — Primary Key  
- `name` — State name  
- `country_id` — FK → `Country.id`

**Constraint:** (`name`, `country_id`) unique combination.

#### **Place**
- `id` — Primary Key  
- `name` — City or locality  
- `state_id` — FK → `State.id`

#### **Area**
- `id` — Primary Key  
- `name` — Area name  
- `zip_code` — Unique ZIP / postal code  
- `place_id` — FK → `Place.id`

---

### 💰 Investment Management

#### **Investment**
- `id` — Primary Key  
- `name` — Investment name  
- `capital_amount` — Decimal (12,2)  
- `investment_period` — Duration (in months/years)  
- `investment_date` — DateTime (UTC)  
- `status` — Enum(`Inactive`, `Active`, `Completed`)  
- `login_id` — FK → `Login.id` (Investor)  
- `staff_id` — FK → `Login.id` (Managing staff)  

**Relationships:**
- Many-to-One → `Login` (Investor and Staff)
- One-to-Many → `InvestmentHistory`
- One-to-Many → `Document`

---

#### **InvestmentHistory**
- `id` — Primary Key  
- `change_in_capital_amount` — Numeric  
- `change_date` — DateTime (UTC)  
- `description` — Text description of update  
- `investment_id` — FK → `Investment.id`  
- `staff_id` — FK → `Login.id`  

**Relationships:**
- Belongs to `Investment`
- Created by `Login` (staff)

---

#### **InvestmentEditPermission**
- `id` — Primary Key  
- `investment_id` — FK → `Investment.id`  
- `admin_id` — FK → `Login.id`  

**Purpose:**  
Grants edit permission to specific admins for a given investment.

**Constraint:**  
Unique (`investment_id`, `admin_id`)

---

### 🧾 Investor Permissions

#### **InvestorEditPermission**
- `id` — Primary Key  
- `admin_id` — FK → `Login.id`  
- `investor_id` — FK → `Login.id`  

**Purpose:**  
Defines which admins can modify investor details.

**Constraint:**  
Unique (`admin_id`, `investor_id`)

---

### 📂 Files & Documents

#### **File**
- `id` — Primary Key  
- `name` — File name  
- `type` — MIME type or extension  
- `size` — File size in bytes  

#### **Document**
- `id` — Primary Key  
- `name` — Document title  
- `category` — Enum(`Account Changes`, `Reports`, `Offering Materials`)  
- `type` — Enum(`Investment`, `Tax`)  
- `document_date` — Date  
- `last_viewed` — DateTime (nullable)  
- `account` — FK → `Login.id` (owner)  
- `investment_id` — FK → `Investment.id` (optional)  
- `file_id` — FK → `File.id`  

**Relationships:**
- Belongs to `Login`  
- Optionally linked to an `Investment`  
- Has associated `File` metadata

---

### 💬 Communication & Logs

#### **Chat**
*(Assumed imported but not shown — likely manages messages or support logs)*

#### **Activity**
- `id` — Primary Key  
- `login_id` — FK → `Login.id`  
- `action` — Short label (e.g., "Created Investment")  
- `activity_msg` — Detailed description  
- `date_time` — Timestamp (UTC)

**Relationships:**
- Belongs to `Login`

---

### 🧠 Pydantic Schemas

Each model has corresponding **Pydantic schemas** for clean request and response handling.  
They follow a consistent pattern:

- **`Base`** — Common fields shared across all variants  
- **`Create`** — Required fields for creation  
- **`Update`** — Optional fields for partial updates  
- **`Read`** — Response model with relational/nested data  

All schemas include `from_attributes = True` for ORM model serialization.

---

### 🔁 Token Management

#### **Token / RefreshToken (not shown in snippet)**
- Manages authentication tokens, expiry tracking, and refresh logic.  
- Supports JWT-based authentication with token revocation capability.

---

📘 **Relationships Summary:**

| Model | Related To | Type |
|--------|-------------|------|
| `Login` | `UserDetail`, `Investment`, `Activity`, `Document` | One-to-One / One-to-Many |
| `UserDetail` | `Login`, `Area`, `File` | One-to-One / Many-to-One |
| `Investment` | `Login`, `InvestmentHistory`, `Document` | Many-to-One / One-to-Many |
| `InvestmentHistory` | `Investment`, `Login` | Many-to-One |
| `Document` | `File`, `Login`, `Investment` | Many-to-One |
| `Area` | `Place` | Many-to-One |
| `Place` | `State` | Many-to-One |
| `State` | `Country` | Many-to-One |

---

✅ **Design Notes**
- All models inherit from `Base` (SQLAlchemy Declarative Base).  
- Cascade deletes ensure data integrity.  
- Enum types used for `InvestmentStatus`, `DocumentType`, and `DocumentCategory`.  
- `UniqueConstraint` used on fields like ZIP code, state-country pairs, and permissions.  
- Pydantic schemas maintain strict typing and validation for request/response handling.


Pydantic schemas:  
- Request / Response variants: Base, Create, Update, Read  

---

## Authentication & Security
- Use strong SECRET_KEY and rotate periodically.  
- Access tokens short-lived (e.g., 15 min), refresh tokens longer (7–30 days).  
- Store refresh tokens server-side for revocation.  
- Hash passwords with bcrypt / argon2.  
- Validate and sanitize file uploads (size limits, mime types).  
- Use HTTPS in production.  
- Implement rate limiting on auth endpoints.  

---

## Frontend structure & conventions
- `src/`
    - `api/` — Axios Investors & hooks (React Query)
    - `components/` — shared UI components
    - `features/` — domain features (Investors, investments, documents, reports)
    - `pages/` — routes
    - `hooks/` — reusable hooks
    - `utils/` — helpers, date, formatters
    - `styles/` — Tailwind config & global styles

Use TypeScript interfaces matching backend schemas for strong typing.  
Centralized auth context and token refresh handling.

---

## Deployment

### cPanel (summary)
- Build frontend (`npm run build`), upload to `public_html` or serve via proxy.  
- Backend: create Python app in cPanel, configure virtualenv & dependencies.  
- Set environment variables in cPanel app config.  
- Configure process manager (Passenger / uWSGI); ensure static files and CORS co

**Production tips**
- Use managed DB, backups, monitoring.  
- Centralized logging (ELK / hosted).  
- Use CDN for static assets.  

---


---

## CI / CD
- GitHub Actions pipeline suggestion:
    - Run linters & tests on PRs  
    - Build frontend artifacts  
    - On main branch: run migrations, build Docker images, push to registry, deploy  
- Store secrets in GitHub Secrets or secret manager.  

---

## Contributing
- Fork repo → create feature branch 
- Follow commit message conventions  
- Include unit tests & update docs for behavior changes  
- At least one maintainer review required  

---



---

## Changelog
Maintain `CHANGELOG.md` for notable updates, migrations, and breaking changes.  

---

## 📂 Project Structure# 📁 Project Structure — IMS_2
```
ims_2/
├── api/                             # ⚙️ FastAPI Backend
│   ├── __pycache__/
│   ├── alembic/                     # Database migrations
│   ├── config/                      # App configurations (DB, settings, etc.)
│   ├── crud/                        # Database operations
│   ├── db/                          # Database connection setup
│   ├── dependencies/                # FastAPI dependencies
│   ├── logs/                        # Log files
│   ├── media/                       # Uploaded media storage
│   ├── middlewares/                 # Custom middlewares
│   ├── migrations/                  # SQLAlchemy migrations
│   ├── models/                      # SQLAlchemy ORM models
│   ├── routes/                      # API endpoints
│   ├── schemas/                     # Pydantic schemas
│   ├── services/                    # Business logic / helper functions
│   ├── uploads/                     # Static uploads (e.g., documents)
│   ├── utils/                       # Utility functions
│   ├── .gitignore
│   ├── alembic.ini
│   ├── main.py                      # FastAPI entrypoint
│   ├── ReadMe.md
│   ├── requirements.txt
│   ├── start_me.sh
│   └── stop_me.sh
│
├── docs/                            # 📚 Documentation files
├── env_1/                           # Environment setup (virtual env, etc.)
│
├── admin/                           # 🧭 React Admin Panel
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── base/
│   │   │   │   ├── Base.tsx
│   │   │   │   └── sidebar.tsx
│   │   │   │
│   │   │   ├── dashboard/
│   │   │   │   └── dashboard.tsx
│   │   │   │
│   │   │   ├── documents/
│   │   │   │   ├── add_document_modal.tsx
│   │   │   │   └── documents.tsx
│   │   │   │
│   │   │   ├── forms/
│   │   │   │   ├── edit_user_modal.tsx
│   │   │   │   ├── register_page1.tsx
│   │   │   │   ├── register_page2.tsx
│   │   │   │   └── register.tsx
│   │   │   │
│   │   │   ├── investments/
│   │   │   │   ├── add_history.tsx
│   │   │   │   ├── edit_history_modal.tsx
│   │   │   │   ├── edit_investment_modal.tsx
│   │   │   │   ├── investment_history.tsx
│   │   │   │   ├── investments_table.tsx
│   │   │   │   ├── investments.tsx
│   │   │   │   ├── new_investment_modal.tsx
│   │   │   │   └── UpdatePermissionsModal.tsx
│   │   │   │
│   │   │   ├── investors/
│   │   │   │   ├── investor_table.tsx
│   │   │   │   ├── investors.tsx
│   │   │   │   └── UpdatePermissionsModal.tsx
│   │   │   │
│   │   │   ├── login/
│   │   │   │   └── login.tsx
│   │   │   │
│   │   │   ├── settings/
│   │   │   │   ├── profile_edit.tsx
│   │   │   │   ├── profile_section.tsx
│   │   │   │   ├── profile_view.tsx
│   │   │   │   └── settings.tsx
│   │   │   │
│   │   │   ├── staff/
│   │   │   │   ├── staff_table.tsx
│   │   │   │   └── staff.tsx
│   │   │
│   │   ├── services/
│   │   │   ├── api/
│   │   │   │   ├── Api_Mutations.tsx
│   │   │   │   └── axiosInstance.ts
│   │   │
│   │   ├── styles/
│   │   │   ├── package.json
│   │   │   └── tailwind.config.js
│   │
│   └── README.md
│
├── investor/                        # 💼 React Investor Panel
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── base/
│   │   │   │   ├── Base.tsx
│   │   │   │   └── sidebar.tsx
│   │   │   │
│   │   │   ├── dashboard/
│   │   │   │   └── dashboard.tsx
│   │   │   │
│   │   │   ├── documents/
│   │   │   │   ├── add_document_modal.tsx
│   │   │   │   └── documents.tsx
│   │   │   │
│   │   │   ├── forms/
│   │   │   │   ├── edit_user_modal.tsx
│   │   │   │   ├── register_page1.tsx
│   │   │   │   ├── register_page2.tsx
│   │   │   │   └── register.tsx
│   │   │   │
│   │   │   ├── investments/
│   │   │   │   ├── add_history.tsx
│   │   │   │   ├── edit_history_modal.tsx
│   │   │   │   ├── edit_investment_modal.tsx
│   │   │   │   ├── investment_history.tsx
│   │   │   │   ├── investments_table.tsx
│   │   │   │   ├── investments.tsx
│   │   │   │   ├── new_investment_modal.tsx
│   │   │   │   └── UpdatePermissionsModal.tsx
│   │   │   │
│   │   │   ├── investors/
│   │   │   │   ├── investor_table.tsx
│   │   │   │   ├── investors.tsx
│   │   │   │   └── UpdatePermissionsModal.tsx
│   │   │   │
│   │   │   ├── login/
│   │   │   │   └── login.tsx
│   │   │   │
│   │   │   ├── settings/
│   │   │   │   ├── profile_edit.tsx
│   │   │   │   ├── profile_section.tsx
│   │   │   │   ├── profile_view.tsx
│   │   │   │   └── settings.tsx
│   │   │   │
│   │   │   ├── staff/
│   │   │   │   ├── staff_table.tsx
│   │   │   │   └── staff.tsx
│   │   │
│   │   ├── services/
│   │   │   ├── api/
│   │   │   │   ├── Api_Mutations.tsx
│   │   │   │   └── axiosInstance.ts
│   │   │
│   │   ├── styles/
│   │   │   ├── App.tsx
│   │   │   ├── package.json
│   │   │   └── tailwind.config.js
│
├── .gitignore
└── README.md

```


Investor Side

---

## 🧭 Investor Side — Layout & Navigation Pages

### 🧩 Base Page (Layout & Routing)

**Path:**  
`investor/src/pages/base/Base.tsx`

**Description:**  
The **Base component** acts as the central layout and routing container for the investor-side application.  
It controls page navigation, authentication verification, and mobile responsiveness for all investor pages including Home, Investments, Documents, Offerings, Help, Emails, and Profile.

**Features:**
- Defines the layout structure (Header, Sidebar, and Main Content).  
- Handles **routing logic** and maps URLs to respective pages.  
- Manages **authentication** using cookies (`access_token`, `role_name`).  
- Supports **mobile sidebar toggle** for smaller screens.  
- Uses `useLocation` and `useNavigate` for route control.  
- Clean and responsive Tailwind CSS layout.

---

### 🧭 Header Component

**Path:**  
`investor/src/pages/base/header.tsx`

**Description:**  
The **Header component** provides top-level navigation, user controls, and responsive menu behavior.  
It includes both desktop navigation and an animated mobile dropdown powered by Framer Motion.

**Features:**
- Dynamic navigation menu with page highlighting.  
- Mobile menu toggle with animation (`framer-motion`).  
- Integrated logout and profile access via icons.  
- Uses `lucide-react` icons (`Menu`, `Settings`, `LogOut`, `HelpCircle`).  
- Opens **Settings/Profile Modal** for user preferences.  
- Displays the RaisonBerg logo prominently.  
- Uses `Cookies` for displaying user information.  
- Responsive and mobile-friendly header layout.

---

### 🧱 Sidebar Component

**Path:**  
`investor/src/pages/base/sidebar.tsx`

**Description:**  
The **Sidebar** provides a fixed side panel containing the RaisonBerg logo and future navigation links.  
Currently simplified for design consistency, it serves as the base for future sidebar expansions.

**Features:**
- Displays the official **RaisonBerg logo**.  
- Prepared structure for adding navigation or quick links.  
- Uses Tailwind CSS for styling and responsiveness.  
- Integrates seamlessly with the Base layout.  
- Hidden on mobile, visible on larger screens (`md+`).  

---

### ⚙️ App Routing Setup

**Path:**  
`investor/src/App.tsx`

**Description:**  
Defines the complete routing structure for the **Investor Panel** using `react-router-dom`.  
Each route corresponds to a key section within the investor dashboard.

**Features:**
- Centralized routing for all investor pages:
  - `/home`
  - `/investments`
  - `/documents`
  - `/offerings`
  - `/emails`
  - `/help`
  - `/profile`
  - `/login`
- Redirects unknown routes to `/home` for error-free navigation.  
- Uses `<Navigate>` for default redirects.  
- Integrates `Base` as the primary container for authenticated routes.  

---


## 🧾 Investor Side — Login Page

![Investor Login Page](./Screenshots/Investor_login.png)

The **Investor Login Page** provides a secure gateway for registered investors to access the system.  
It is designed with a **minimal and responsive interface**, ensuring smooth access across devices.  

### 🔹 Key Features
- 🔒 **Secure Authentication:** Investors must provide valid credentials (username and password) to access their dashboard.  
- 👁️ **Password Visibility Toggle:** Allows users to view or hide their password input for ease of use.  
- ⚠️ **Forgot Password Option:** Provides a link for password recovery in case of credential loss.  
- 💻 **Responsive Design:** Optimized for both desktop and mobile screens for seamless user experience.  

### 🎯 Purpose
This page ensures that only verified investors can access the investment management features, maintaining data security and system integrity.



## 💼 Investor Side — Active Investments

![Active Investments Page](../Screenshots/investor_homepage.png)
![alt text](image.png)

The **Active Investments** page provides investors with a clear and comprehensive overview of their current investment portfolio.  
It highlights key financial metrics and visual performance insights, enabling users to track progress and returns effectively.

### 🔹 Key Features
- 📊 **Investment Summary:** Displays total number of active investments, total contributions, and total distributions.  
- 💰 **Real-Time Data:** Automatically updates investment totals and performance indicators using backend data.  
- 📈 **Investment Performance Chart:** Visual representation comparing capital contributions versus distributions for each investment.  
- 📋 **Investment Details Table:** Presents a detailed breakdown of each investment, including contributions, distributions, and total valuation.  
- 🧭 **Sidebar Navigation:** Quick access to sections like **Portfolio** and **Recent Activity** for better workflow.  
- 💻 **Responsive Dashboard:** Designed for clarity and accessibility on both desktop and mobile devices.

### 🎯 Purpose
This page helps investors monitor and evaluate their investment performance in real-time, ensuring transparency and data-driven decision-making within the RaisonBerg Investment Management System.



## 📊 Investor Side — Investment Portfolio

![Investment Portfolio Page](./Screenshots/investor_portfolio.png)

The **Investment Portfolio** page offers a complete overview of an investor’s holdings, displaying contributions, distributions, and overall investment performance in a clear and structured layout.  
It enables users to track how their investments are performing and assess their total returns at a glance.

### 🔹 Key Features
- 💼 **Investment Summary:** Displays total investments, total contributions, and total distributions with dynamic values fetched from the backend.  
- 📋 **Investment Details Table:** Presents a detailed breakdown of each investment, including contributions, distributions, and total valuation.  
- 💰 **Aggregated Totals:** Summarizes total capital invested and total amount distributed across all investments.  
- 🧭 **Sidebar Navigation:** Quick links to **Active Investments** and **Recent Activity** sections for easy navigation.  
- 💻 **Responsive Layout:** Ensures readability and accessibility across desktop, tablet, and mobile devices.  

### 🎯 Purpose
This page helps investors analyze their investment portfolio’s overall performance and financial status, allowing them to make informed investment decisions within the **RaisonBerg Investment Management System**.



## 🕒 Investor Side — Recent Activity

![Recent Activity Page](./Screenshots/Investor_Recent_Activity.png)

The **Recent Activity** page provides investors with a chronological log of their most recent account and investment-related activities.  
This feature ensures transparency and helps investors stay informed about every transaction or system update affecting their portfolio.

### 🔹 Key Features
- 🗓️ **Activity Timeline:** Displays all recent transactions, updates, and system activities in reverse chronological order.  
- 💵 **Distribution Records:** Shows details of received distributions, including date and amount.  
- 🔔 **Account Updates:** Lists actions such as profile changes, investment updates, or other system notifications.  
- 🧭 **Sidebar Navigation:** Seamlessly switch between **Active Investments**, **Portfolio**, and **Recent Activity**.  
- 💻 **Clean and Responsive Design:** Optimized layout for readability and accessibility across all devices.  

### 🎯 Purpose
This page enhances **transparency and user engagement** by keeping investors informed about every important update related to their account and investments within the **RaisonBerg Investment Management System**.


## 💼 Investor Side — Investment Summary

![Investment Summary Page](./Screenshots/investor_investments.png)

The **Investment Summary** page gives investors a clear overview of their active investments, including capital amount, duration, start date, and status.  
It provides an organized table layout that allows users to quickly review and export their investment information for better tracking and management.

### 🔹 Key Features
- 💰 **Capital Overview:** Lists each investment’s capital amount and duration with accurate, real-time values.  
- 🗓️ **Investment Details:** Displays the investment start date and active period for easy monitoring.  
- 📋 **Status Indicator:** Shows whether each investment is currently active or completed.  
- 👤 **Investor Column:** Identifies the investor associated with each investment entry.  
- 📤 **Export Option:** Offers a one-click data export for reporting or personal record purposes.  
- ⚙️ **Filter Function:** Provides a quick filter (e.g., “All”) to narrow down investment records.  
- 💻 **Responsive UI:** Clean and professional interface optimized for desktops and tablets.  

### 🎯 Purpose
This page allows investors to conveniently monitor their investments and maintain financial clarity within the **RaisonBerg Investment Management System**.


## 📂 Investor Side — Documents Management

![Documents Page](./Screenshots/investor_documents.png)

The **Documents** page provides investors with a centralized location to access all their investment-related and tax-related documents.  
It allows users to filter, view, and download files conveniently, ensuring secure and organized document management.

### 🔹 Key Features
- 🧾 **Tabbed View:** Separates documents into **Investment Documents** and **Tax Documents** for better organization.  
- 🔍 **Filter Options:** Allows filtering by **Category**, **Date**, and **Status** for quick document retrieval.  
- 📄 **Document Table:** Displays key details such as **Category**, **Name**, **Size**, and **Date** in a structured table format.  
- 👁️ **View Option:** Enables users to preview document details directly within the application.  
- ⬇️ **Download Functionality:** Provides an easy one-click download for any document.  
- 🧭 **Responsive Interface:** Designed to adapt seamlessly across desktop and tablet devices.  

### 🎯 Purpose
This page helps investors easily manage their investment and tax-related documents within the **RaisonBerg Investment Management System**, improving accessibility, security, and user convenience.



## 👤 Investor Side — Profile & Account Settings

![Investor Profile Page](./Screenshots/investor_profile.png)

The **Investor Profile** page allows investors to view and manage their personal information, contact details, and account security settings.  
It provides a clean and intuitive interface for updating essential information while maintaining security and data integrity.

### 🔹 Key Features
- 🧑 **Profile Overview:** Displays the investor’s name, email, and assigned role in the platform.  
- 📞 **Contact Information:** Shows primary and alternate phone numbers, email, and address for easy communication management.  
- 🛡️ **Security and Access:** Includes password management options, allowing users to change or update their password securely.  
- 🏠 **Address Management:** Enables investors to keep their address details up-to-date for accurate record-keeping.  
- 💻 **Responsive Layout:** Ensures smooth accessibility and optimal viewing on all devices.  

### 🎯 Purpose
This page empowers investors to manage their personal and security information within the **RaisonBerg Investment Management System**, ensuring both convenience and privacy.


Admin side

---

### 🧩 Base Page (Layout & Routing)

**Path:**  
`admin/src/pages/base/Base.tsx`

**Description:**  
The **Base component** serves as the primary layout and routing container for all major admin pages (Dashboard, Staff, Investors, Investments, Documents, and Settings).  
It ensures consistent navigation, authentication checks, and responsive design across the admin interface.

**Features:**
- Centralized page management and routing logic.  
- Responsive sidebar for navigation (desktop + mobile drawer).  
- Header bar for mobile view with page title and menu toggle.  
- Role-based authentication check using cookies.  
- Smooth navigation using React Router and Lucide icons.  
- Clean Tailwind-based layout with sticky top bar.

---

### 🧭 Sidebar Component

**Path:**  
`admin/src/pages/base/sidebar.tsx`

**Description:**  
The **Sidebar** component provides a structured navigation menu for the admin panel.  
It includes icons, active state highlights, and responsive design for mobile and desktop.

**Features:**
- Lucide icons for each navigation item (Dashboard, Staff, Investors, etc.).  
- Active link highlighting based on the current route.  
- Collapsible drawer for mobile view.  
- Dynamic navigation using `useNavigate()` and `useLocation()`.  
- Branded logo section at the top.  

---

### 🧾 Register Staff Component

**Path:**  
`admin/src/pages/forms/register.tsx`

**Description:**  
The **RegisterStaff** component handles multi-step registration of new staff or investors.  
It uses two subpages (`register_page1.tsx` and `register_page2.tsx`) to collect login credentials and personal details.

**Features:**
- Two-step registration workflow (Login → Details).  
- File upload with Base64 image encoding.  
- Axios API integration for backend registration.  
- React Query for automatic cache invalidation.  
- Validation and error handling with `showToast`.  
- Role-based payload customization (e.g., investor fields).  
- Tailwind-styled responsive form layout.

---

### ⚙️ App Routing Setup

**Path:**  
`admin/src/App.tsx`

**Description:**  
Defines the routing structure for the admin panel using **React Router**.  
Each major section (`Dashboard`, `Staff`, `Investors`, `Investments`, `Documents`, `Settings`, `Login`) is mapped to a route.

**Features:**
- Centralized routing via `react-router-dom`.  
- Supports role-based route redirection.  
- Imports `Base` component as the main container for authenticated routes.  
- Clean URL mapping for all core pages.  

---



### 🧩 Admin Login Page

![adminLogin Page](./Screenshots/admin_login.png)

**Path:**  
`admin/src/pages/login/login.tsx`

**Description:**  
This page allows administrators to log in to the dashboard using their credentials.  
It includes form validation, password visibility toggle, and authentication integration with the backend.

**Features:**
- Clean, minimal card-centered layout.  
- Username and password input fields.  
- Password visibility toggle icon.  
- “Sign In” button with Tailwind hover effects.  
- Error message for invalid credentials.  
- Redirects authenticated users to the dashboard.  
- Uses Axios for API requests and React state for form management.



### 📊 Admin Dashboard Page

![adminDashboard Page](./Screenshots/admin_dashboard.png)


**Path:**  
`admin/src/pages/dashboard/dashboard.tsx`

**Description:**  
The Admin Dashboard provides an overview of key financial and operational metrics within the investment management system.  
It includes real-time insights into investors, investments, and capital performance.

**Features:**
- Displays total number of investors, active investments, and total capital.  
- “Capital Growth” line chart visualizing performance over time.  
- “Investment Status Distribution” pie chart for investment activity breakdown.  
- Filter options: All Time, Last Year, Last Month.  
- Sidebar navigation for quick access to sections like Staff, Investors, Investments, Documents, and Settings.  
- Fully responsive and styled with Tailwind CSS.



### 👥 Staff Management Page

![staff Page](./Screenshots/admin_staff.png)


**Path:**  
`admin/src/pages/staff/staff.tsx`

**Description:**  
The Staff Management Page allows the admin to manage all staff members within the system.  
Admins can view, edit, and add staff members, as well as monitor their roles and account statuses.

**Features:**
- Displays staff details such as **Name**, **Username**, **Email**, **Role**, **Contact**, and **Status**.  
- “Add Staff” button to create new admin or sub-admin accounts.  
- “Edit” action to modify staff information or permissions.  
- Active status badges for easy visibility.  
- Clean, table-based layout with intuitive user experience.  
- Sidebar navigation for seamless movement across different admin sections.



### 👥 Investors Page

![investors Page](./Screenshots/admin_investor.png)


**Path:**  
`admin/src/pages/investors/investors.tsx`

**Description:**  
The Investors page provides a complete overview of all investors registered in the system.  
Admins can view, search, and manage investor details efficiently.

**Features:**
- Displays a list of investors with key information:
  - **Name**
  - **Email**
  - **Contact Number**
  - **Total Investments**
  - **Total Amount**
  - **Status**
- Built-in **search bar** to quickly find investors by name or email.  
- **Status filters** (All, Active, Inactive) for better data organization.  
- **Edit** action to update investor details.  
- **Add Investor** button to register new investors.  
- Clean and responsive table layout for optimal readability.


### 💰 Investments Page

![investments Page](./Screenshots/admin_investments.png)


**Path:**  
`admin/src/pages/investments/investments.tsx`

**Description:**  
The Investments page displays all active and past investments recorded in the system.  
Admins can view, filter, and manage investment records efficiently.

**Features:**
- Displays a structured table with columns:
  - **ID**
  - **Amount**
  - **Period (Months)**
  - **Date and Time**
  - **Status**
  - **Investor**
  - **Staff**
  - **Edit**
- **Search bar** for quick filtering by ID, name, amount, or status.  
- **Status filter dropdown** to view investments by category (Active, Completed, Pending).  
- **Edit icon** allows modification of investment details.  
- Responsive table design ensuring clarity across all screen sizes.




### 📂 Document Management Page

![Documents Page](./Screenshots/admin_documents.png)

**Path:**  
`admin/src/pages/documents/documents.tsx`

**Description:**  
The Document Management page allows administrators to manage and organize all investment-related and tax-related documents efficiently.  
It includes sorting, filtering, uploading, and document access functionalities.

**Features:**
- **Tabbed view** for switching between:
  - *Investment documents*
  - *Tax documents*
- **Filter Options**:
  - Category  
  - Account  
  - Date Range  
  - Status
- **Document Table** with columns:
  - Account  
  - Name  
  - Category  
  - Size  
  - Date  
  - Last Open  
  - Actions (View, Download, Delete)
- **Add New Document** button for uploading new files.
- Responsive and modern UI for easy management.



### ⚙️ Settings Page

![Settings Page](./Screenshots/admin_settings.png)

**Path:**  
`admin/src/pages/settings/settings.tsx`

**Description:**  
The Settings page allows users (admins or staff) to view and manage their personal information securely.  
It provides options to update profile details and manage contact information.

**Features:**
- **Profile Overview**
  - Displays user’s **Full Name**, **Job Title**, and **Email Address**.
  - Clearly marks administrator-managed fields.
- **Contact Information**
  - Shows **Address**, **Primary Contact**, and **Secondary Contact**.
- **Edit Profile** button allows updating editable details.
- **Logout** option for secure sign-out.
- Clean card-based layout with consistent design.

