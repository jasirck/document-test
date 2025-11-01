import pypandoc

# RaisonBerg project
RaisonBerg IMS (Investment Management System)

## 📖 Overview
RaisonBerg  is an **Investment Management System** designed to streamline client onboarding, investment tracking, document management, and reporting.  
The system provides a **responsive dashboard**, role-based access control, and integration with backend APIs for secure and efficient management.  

---

## 🚀 Features
- 🔐 **Authentication & Authorization** (JWT, role-based access)
- 📊 **Dashboard** with investment insights & statistics
- 🧑‍💼 **Client Management** (register, update, list with pagination & search)
- 💰 **Investment Tracking** (portfolio details, returns, performance)
- 📂 **Document Management** (upload, view, download)
- 📑 **Reports & Offerings** (generate and view investment reports)
<!-- - 📧 **Email & Notifications** (client communication) -->

---

## 🏗️ Tech Stack
- **Frontend:** React (TypeScript), TailwindCSS, React Query
- **Backend:** FastAPI (Python), SQLAlchemy (async), Pydantic  
- **Database:** MySql  
- **Auth:** JWT-based authentication with token refresh  
- **Deployment:** cPanel 

---

## 📂 Project Structure
```bash
raisonberg-ims/
├── backend/                  # FastAPI backend
│   ├── app/
│   │   ├── models/           # SQLAlchemy ORM models
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── routes/           # API endpoints
│   │   ├── services/         # Business logic
│   │   └── main.py           # FastAPI entrypoint
│   └── requirements.txt
│
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── pages/            # Dashboard, Clients, Reports, etc.
│   │   ├── components/       # UI components
│   │   ├── services/         # API services with Axios
│   │   ├── hooks/            # React Query hooks
│   │   └── App.tsx
│   └── package.json
│
└── README.md
