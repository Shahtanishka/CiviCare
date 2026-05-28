# CiviCare 🏛️💧
### AI-Powered Municipal Water Governance System

CiviCare is a full-stack municipal water management platform built for Phaltan Municipal Council. It digitises water connection applications, automated billing, complaint management, and citizen communication — replacing a fully manual process with an end-to-end data-driven system.

---

## 🚀 Features

| Module | Description |
|---|---|
| 🔌 Water Connections | Online application with Aadhaar + Property document upload |
| 💰 Automated Billing | Auto-calculated water bills with downloadable PDF receipts |
| 📢 Complaints | Severity-based prioritisation with SLA timers (4–72 hrs), duplicate detection |
| 🤖 AI Chatbot | Multilingual citizen support in Marathi / Hindi / English via Gemini AI |
| 🧾 Bill Explainer | AI explains your bill in Marathi/Hindi (Gemini) |
| 📣 Announcements | Officer posts announcements with AI text suggester + SMS via Twilio |
| 🎙️ Speech to Text | Voice-based complaint filing (elderly-friendly, Marathi/Hindi) |
| 
| 👷 Plumber Portal | Separate portal showing only assigned complaints |
| 📊 Dashboards | Role-based dashboards for Citizens, Officers, Corporators |

---

## 🛠️ Tech Stack

**Backend**
- Python, FastAPI, SQLAlchemy ORM
- PostgreSQL (schema: 8+ normalised tables)
- JWT Authentication, Role-based access (6 user types)
- ReportLab (PDF generation)

**Frontend**
- React, Vite
- Glassmorphism UI (terracotta/saffron theme)

**Cloud & Integrations**
- AWS EC2 + S3 (deployment)
- Gemini AI API (chatbot, bill explainer, announcement suggester)
- Twilio (SMS announcements)
- Cloudinary (document/image uploads)

---

## 👥 User Roles

| Role | Access |
|---|---|
| Citizen | Apply for connection, view bills, file complaints, chat with AI |
| Officer | Manage connections, billing, complaints, announcements |
| Plumber | View and update assigned complaints |
| Corporator | Ward-level complaint and supply transparency dashboard |
| Public | Public dashboard — no login required |

---

## ⚙️ Local Setup

### Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL 14+
- Gemini API Key (free — [aistudio.google.com](https://aistudio.google.com))
- Twilio Account (free trial — [twilio.com](https://twilio.com))
- Cloudinary Account

---

### Step 1 — Create Database
```bash
psql -U postgres
CREATE DATABASE civicare_db;
\q
```

### Step 2 — Backend Setup
```bash
cd backend
cp .env.example .env
# Fill in your credentials in .env

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Step 3 — Seed Sample Data
```bash
cd backend
python simulate_data.py
```
This creates 5 wards, 1 officer, 3 plumbers, 2 corporators, and sample citizens/connections/complaints.

### Step 4 — Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at: http://localhost:3000

---

## 🔐 Environment Variables

Copy `backend/.env.example` to `backend/.env` and fill in:

```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/civicare_db
SECRET_KEY=your-secret-key
GEMINI_API_KEY=your_gemini_key
CLOUDINARY_CLOUD=your_cloudinary_cloud
CLOUDINARY_PRESET=your_cloudinary_preset
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx
```

---

## 🧪 Demo Login Credentials (after seeding)

| Role | Email | Password |
|---|---|---|
| Officer | officer@phaltan.gov.in | officer123 |
| Plumber | plumber1@phaltan.gov.in | plumber123 |
| Citizen | Consumer Number (PMC-YYYY-X) | Consumer Number |

---

## 📁 Project Structure

```
civicare/
├── backend/
│   ├── app/
│   │   ├── routers/        # API route handlers
│   │   ├── models/         # SQLAlchemy DB models
│   │   ├── ml/             # Billing calculator logic
│   │   ├── main.py         # FastAPI app entry point
│   │   ├── database.py     # DB connection
│   │   └── config.py       # App config
│   ├── simulate_data.py    # Database seeder
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   └── src/
│       ├── pages/          # React page components
│       ├── App.jsx
│       └── main.jsx
└── README.md
```

---

## 🤖 AI Features Summary

| Feature | Trigger | API Used |
|---|---|---|
| Citizen Chatbot | Citizen → Assistant tab | Gemini 2.0 Flash |
| Bill Explainer | Citizen → Bills → Explain My Bill | Gemini |
| Announcement Suggester | Officer → Announcements | Gemini |
| SMS Announcements | Officer → Send SMS checkbox | Twilio |
| Speech to Text | Complaint description field | Browser Web Speech API |
| Duplicate Complaint Detection | Auto on complaint submit | Local DB logic |

---

## 👩‍💻 Built By

**Tanishka Shah** — Final Year B.Tech Computer Engineering

[GitHub](https://github.com/Shahtanishka) 
