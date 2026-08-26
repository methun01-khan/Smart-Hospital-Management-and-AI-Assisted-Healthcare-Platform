# 🏥 Smart Hospital Management & AI-Assisted Healthcare Platform

An intelligent, secure, and modern **Hospital Management System** integrating Electronic Medical Records (EMR), appointment management, laboratory services, pharmacy, billing, healthcare analytics, and **AI-powered disease-risk prediction with Explainable AI (SHAP)**.

> 🚀 **Live Demo:** https://smart-hospital-managment.netlify.app/

---

## 🌟 Overview

**Smart Hospital Management & AI-Assisted Healthcare Platform** is a full-stack healthcare management solution designed to centralize hospital operations and provide AI-assisted clinical decision support.

The platform combines:

* 🧑‍⚕️ Patient & Doctor Management
* 📅 Smart Appointment Scheduling
* 🏥 Electronic Medical Records (EMR)
* 🤖 AI Disease Risk Prediction
* 🧠 Explainable AI with SHAP
* 💊 Digital Prescription
* 🧪 Laboratory Information System
* 💊 Pharmacy & Inventory
* 💳 Billing & Insurance
* 📊 Healthcare Analytics
* 🔔 Real-Time Notifications
* 🔐 RBAC & Security Audit
* 🔗 REST API & WebSocket Integration

---

## 🚀 Key Features

### 🤖 AI Clinical Decision Support

* Multi-disease risk prediction
* Diabetes risk assessment
* Cardiovascular risk assessment
* Hypertension risk assessment
* CKD risk assessment
* XGBoost-based prediction
* SHAP feature attribution
* Risk classification: **Low / Medium / High**
* Prediction history
* High-risk patient alerts

**ML Pipeline:**

```text
Patient Biomarkers
       ↓
Data Validation
       ↓
StandardScaler
       ↓
XGBoost
       ↓
Risk Probability
       ↓
TreeSHAP
       ↓
Clinical Decision Support
```

> ⚠️ AI predictions are intended for clinical decision support and risk assessment only. They are **not medical diagnoses** and should be interpreted by qualified healthcare professionals.

---

## 🏥 Electronic Medical Records

Complete longitudinal patient records including:

* Patient profile
* Medical history
* Clinical encounters
* Diagnoses
* Vital signs
* Allergies
* Treatment history
* Doctor notes
* Medical timeline
* EMR export

---

## 📅 Smart Appointment & Triage

Features:

* Doctor availability
* Smart appointment slots
* Appointment booking
* Patient check-in
* Appointment status
* Specialist recommendation
* NLP-based symptom triage
* Real-time appointment updates

---

## 💊 Digital Prescription

The e-Prescription module supports:

* Medication management
* Dosage & frequency
* Treatment duration
* Clinical instructions
* Drug interaction validation
* Digital signatures
* Pharmacy dispatch
* Prescription printing

---

## 🧪 Laboratory Information System

Manage:

* Diagnostic orders
* Laboratory tests
* Sample processing
* Test results
* Reference ranges
* Biomarker flags
* Digital reports
* Doctor notifications

---

## 💊 Pharmacy Management

Features:

* Medicine inventory
* Batch tracking
* Stock monitoring
* Minimum stock thresholds
* Expiry tracking
* Low-stock alerts
* Restocking
* Prescription-based dispensing

---

## 💳 Billing & Insurance

The billing module provides:

* Invoice generation
* Patient billing
* Insurance claims
* Insurance coverage
* Patient copay
* Payment tracking
* Outstanding invoices
* Revenue analytics
* PDF invoices

---

## 📊 Healthcare Analytics

Hospital operations dashboard includes:

* Patient analytics
* Appointment analytics
* Revenue analytics
* Bed occupancy
* Average length of stay
* AI prediction statistics
* Readmission-risk analytics
* Disease distribution
* Hospital performance metrics

---

## 🔐 Security & Governance

Security features include:

* Role-Based Access Control (RBAC)
* Object-level permissions
* Secure authentication
* Audit trails
* Cryptographic audit logging
* API security
* Protected medical records
* Secure file access
* Environment-based secrets

---

## 👥 User Roles

| Role               | Main Responsibilities                             |
| ------------------ | ------------------------------------------------- |
| 👑 Admin           | Hospital administration & analytics               |
| 👨‍⚕️ Doctor       | Patients, EMR, prescriptions & clinical decisions |
| 🧑 Patient         | Appointments, records & health information        |
| 🧑‍💼 Receptionist | Registration & appointment management             |
| 🧪 Lab Technician  | Tests & laboratory reports                        |
| 💊 Pharmacist      | Medicines & inventory                             |

---

## 🛠️ Technology Stack

### Frontend

* Next.js
* TypeScript
* Tailwind CSS
* React
* Recharts
* Modern responsive UI

### Backend

* Python
* Django / Django REST Framework
* FastAPI
* Django Channels
* REST API
* WebSocket

### Database & Infrastructure

* PostgreSQL
* Redis
* Celery
* AWS S3 / Object Storage

### AI / Machine Learning

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Joblib
* SHAP

### API & Real-Time

```text
REST API
WebSocket
Django Channels
Redis Pub/Sub
OpenAPI 3.1
```

---

## 🏗️ System Architecture

```text
                    ┌───────────────┐
                    │    Users      │
                    └───────┬───────┘
                            ↓
                    ┌───────────────┐
                    │   Next.js     │
                    │   Frontend    │
                    └───────┬───────┘
                            ↓
                 ┌─────────────────────┐
                 │ REST / WebSocket API│
                 └──────────┬──────────┘
                            ↓
                  ┌──────────────────┐
                  │ Django / FastAPI │
                  └───────┬──────────┘
                          ↓
          ┌───────────────┼───────────────┐
          ↓               ↓               ↓
    PostgreSQL          Redis          AI/ML Engine
          ↓               ↓               ↓
     Hospital Data     Real-Time       XGBoost
                       Events          + SHAP
```

---

## 🧠 AI Research Component

The AI engine uses structured clinical features such as:

* Age
* Blood glucose
* Blood pressure
* BMI
* Cholesterol
* Kidney function
* Family history
* Smoking status
* Other clinical biomarkers

Models can be evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC
* Sensitivity
* Specificity
* Confusion Matrix

Explainability is provided using **SHAP** to identify important model features.

---

## 🔗 API Examples

```http
POST /api/v1/ai/predict/diabetes
```

Generate diabetes risk prediction and SHAP feature contributions.

```http
GET /api/v1/patients/{patient_id}/emr
```

Retrieve a patient's longitudinal EMR.

```text
WS /ws/notifications/live/
```

Real-time notification and event communication.

---

## 📂 Project Structure

```text
smart-hospital/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── services/
│   └── utils/
│
├── backend/
│   ├── accounts/
│   ├── patients/
│   ├── doctors/
│   ├── appointments/
│   ├── medical_records/
│   ├── laboratory/
│   ├── pharmacy/
│   ├── billing/
│   ├── notifications/
│   └── analytics/
│
├── ai/
│   ├── datasets/
│   ├── preprocessing/
│   ├── training/
│   ├── models/
│   └── inference/
│
├── docs/
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/smart-hospital-management.git
cd smart-hospital-management
```

### 2. Install Frontend

```bash
cd frontend
npm install
npm run dev
```

### 3. Install Backend

```bash
cd backend
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run migrations:

```bash
python manage.py migrate
```

Start server:

```bash
python manage.py runserver
```

---

## 🔑 Environment Variables

Create `.env`:

```env
SECRET_KEY=your_secret_key
DEBUG=False

DATABASE_URL=your_postgresql_url

REDIS_URL=your_redis_url

JWT_SECRET=your_jwt_secret

AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_STORAGE_BUCKET_NAME=your_bucket

AI_MODEL_PATH=./models/model.joblib
```

Never commit `.env` or API keys to GitHub.

---

## 🐳 Docker

Run the complete system using:

```bash
docker-compose up --build
```

---

## 📸 Screenshots

Add screenshots of:

* Dashboard
* AI Risk Prediction
* EMR
* Appointment Management
* Prescription
* Laboratory
* Pharmacy
* Billing
* Analytics
* Security Audit

Example:

```markdown
![AI Dashboard](screenshots/ai-dashboard.png)
![EMR](screenshots/emr.png)
![Analytics](screenshots/analytics.png)
```

---

## 🎯 Project Objectives

1. Digitize hospital operations.
2. Centralize patient medical information.
3. Improve appointment and clinical workflows.
4. Provide AI-assisted disease-risk assessment.
5. Improve healthcare analytics.
6. Provide explainable AI predictions.
7. Improve data security and auditability.
8. Build a scalable healthcare software platform.

---

## 🔬 Future Research

Potential future improvements:

* Medical image analysis
* LLM-based clinical assistant
* FHIR interoperability
* Wearable-device integration
* Predictive readmission modeling
* Federated learning
* Multimodal healthcare AI
* Advanced clinical NLP
* Voice-based healthcare assistant

---

## ⚠️ Medical Disclaimer

This project is an **educational and research-oriented healthcare software system**.

AI-generated predictions are intended only for **risk assessment and clinical decision support**. They must not be considered a medical diagnosis, treatment recommendation, or substitute for professional medical judgment.

---

## 👨‍💻 Developer

**Md. Methun Hossain**

CSE Final Year Student
Green University of Bangladesh

### 🔗 Live Project

https://smart-hospital-managment.netlify.app/

---

## ⭐ Support

If you find this project useful, please consider giving the repository a ⭐ star.

---

## 📄 License

This project is developed for **educational, academic, portfolio, and research purposes**.

Add an appropriate open-source license before redistributing the project.
