# 🏥 Hospital Management System (HMS) - V2

![Flask](https://img.shields.io/badge/Backend-Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Vue.js](https://img.shields.io/badge/Frontend-Vue.js-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Styling-Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Cache%20%26%20Broker-Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Async%20Jobs-Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)

A full-stack, role-based **Hospital Management System (HMS)** web application designed to streamline hospital operations. It eliminates manual record-keeping and scheduling conflicts by providing dedicated portals for **Admins**, **Doctors**, and **Patients**, backed by automated background jobs and Redis caching for high performance.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Tech Stack](#-tech-stack)
- [Role-Based Features](#-role-based-features)
- [Background Jobs & Caching](#-background-jobs--caching)
- [Core Data Models](#-core-data-models)
- [Local Setup & Installation](#-local-setup--installation)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [License](#-license)

---

## 📖 Overview

Many hospitals struggle with disconnected software or manual registers, leading to double-booked appointments, lost medical histories, and inefficient workflows. **HMS - V2** solves this by centralizing:
- **Role-Based Access Control (RBAC):** Secure authentication (JWT / Flask-Security) separating Admin, Doctor, and Patient privileges.
- **Conflict-Free Scheduling:** Prevents multiple appointments for the same doctor at the same date and time.
- **Complete Medical History:** Tracks diagnoses, prescriptions, and doctor notes across every visit.
- **Automated Workflows:** Scheduled daily patient reminders, monthly doctor activity reports, and on-demand asynchronous CSV exports.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend API** | Flask (Python) |
| **Frontend UI** | Vue.js (with Jinja2 used strictly as the entry point) |
| **Styling** | Bootstrap |
| **Database** | SQLite (created programmatically via ORM/models) |
| **Caching** | Redis (with cache expiry for optimized API performance) |
| **Task Queue & Scheduler** | Celery + Redis (for scheduled & user-triggered async jobs) |

---

## ✨ Role-Based Features

### 🛡️ Admin (Hospital Staff)
*Pre-existing superuser created programmatically upon database initialization (no public admin registration).*
- **Overview Dashboard:** Displays real-time metrics for total doctors, patients, and appointments.
- **Doctor Management:** Add, update, remove, or blacklist doctor profiles (name, specialization, availability).
- **Patient Management:** View, edit, or blacklist patient profiles.
- **Appointment Oversight:** View and manage all upcoming and past appointments across the hospital.
- **Advanced Search:** Search doctors by name/specialization and patients by name, ID, or contact information.

### 👨‍⚕️ Doctor
- **Schedule Dashboard:** View upcoming appointments for the day and week, along with assigned patients.
- **Availability Management:** Set and update personal availability for the upcoming 7 days.
- **Appointment Execution:** Dynamically update appointment statuses (`Booked` → `Completed` / `Cancelled`).
- **Clinical Records:** Log diagnosis, prescriptions, and treatment notes for completed visits, and review full patient medical histories for informed consultations.

### 🧑‍💼 Patient
- **Self-Service Onboarding:** Register, log in, and manage personal profile details.
- **Doctor Discovery:** Browse all medical departments/specializations, read doctor profiles, and view 7-day doctor availability.
- **Appointment Booking:** Book, reschedule, or cancel appointments with built-in double-booking prevention.
- **Medical History:** Access upcoming appointment statuses and past treatment records (diagnoses, prescriptions, and notes).
- **Data Export:** Trigger an asynchronous CSV export of complete treatment history directly from the dashboard.

---

## ⚙️ Background Jobs & Caching

### 1. Scheduled Daily Reminders (Celery Beat)
- Runs automatically every morning.
- Checks for patients with appointments scheduled for the current day and dispatches reminders (via Email / Google Chat Webhook / SMS) prompting them to visit at their scheduled time.

### 2. Monthly Activity Report (Celery Beat)
- Triggered on the **1st of every month**.
- Generates a formatted **HTML report** for each doctor summarizing the previous month's completed appointments, diagnoses provided, and treatments prescribed, and delivers it via email.

### 3. User-Triggered CSV Export (Celery Async Task)
- Patients can request a downloadable CSV of their full treatment history (`user_id`, `username`, `consulting_doctor`, `appointment_date`, `diagnosis`, `treatment`, `next_visit`, etc.).
- Processed asynchronously in the background; alerts the user once the file is ready for download.

### 4. Performance & Caching (Redis)
- Implements Redis caching with configurable TTL (expiry) on frequently accessed API endpoints (such as department listings, doctor profiles, and availability) to reduce database load and improve response times.

---

## 🗄️ Core Data Models

The SQLite database is initialized programmatically via application models:
- **User:** Differentiates `Admin`, `Doctor`, and `Patient` roles with authentication credentials.
- **Department / Specialization:** `id`, `name`, `description`, `doctors_registered`.
- **Appointment:** `id`, `patient_id`, `doctor_id`, `date`, `time`, `status` (`Booked`, `Completed`, `Cancelled`).
- **Treatment:** `id`, `appointment_id`, `diagnosis`, `prescription`, `notes`, `next_visit`.

---

## 🚀 Local Setup & Installation

### Prerequisites
Ensure you have the following installed on your local machine:
- Python 3.8+
- Redis Server
- Node.js & npm *(only if using Vue CLI)*

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Set Up Virtual Environment & Install Dependencies
```bash
python -m venv venv

# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate

pip install -r requirements.txt
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory (or update `config.py`) with your local settings:
```env
SECRET_KEY=your_secret_key
JWT_SECRET_KEY=your_jwt_secret
REDIS_URL=redis://localhost:6379/0
MAIL_SERVER=localhost
MAIL_PORT=1025
# Add Google Chat Webhook URL or SMTP credentials if applicable
```

### 4. Start Redis Server
```bash
redis-server
```

### 5. Start Celery Worker & Celery Beat
Open two separate terminals (with the virtual environment activated):

**Terminal 1 – Celery Worker:**
```bash
celery -A app.celery worker --loglevel=info
```

**Terminal 2 – Celery Beat (Scheduler):**
```bash
celery -A app.celery beat --loglevel=info
```

### 6. Run the Flask Application
*(The SQLite database and default Admin user will be created programmatically on first run.)*
```bash
python app.py
```

Access the application at `http://127.0.0.1:5000`.

---

## 📁 Project Structure

```text
hospital-management-system-v2/
├── app.py                  # Flask application entry point & programmatic DB init
├── config.py               # App, SQLite, Redis, Celery, and Mail configurations
├── models.py               # SQLAlchemy database models (User, Department, Appointment, Treatment)
├── tasks.py                # Celery tasks (Daily reminders, Monthly HTML report, CSV export)
├── routes/                 # API endpoints (Auth, Admin, Doctor, Patient)
├── static/                 # Vue.js components, JS logic, and assets
├── templates/              # Jinja2 entry-point HTML template (index.html)
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---


| ![Admin](https://via.placeholder.com/300x180?text=Admin+Dashboard) | ![Doctor](https://via.placeholder.com/300x180?text=Doctor+Portal) | ![Patient](https://via.placeholder.com/300x180?text=Patient+Portal) |

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
