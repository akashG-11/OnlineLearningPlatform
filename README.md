# 📚 Learning Management System (LMS)

A full-stack **Learning Management System (LMS)** built using **Django REST Framework** and **React.js**, designed to deliver structured, interactive, and scalable online education.

This platform supports **role-based access**, **video-based learning**, **quizzes**, **team management**, and **analytics dashboards** for both admins and students.

---

## 🚀 Key Features

### 🔐 Authentication & Authorization

* JWT-based authentication (Access + Refresh tokens)
* Role-based access control (**Admin / Student**)
* Protected routes with automatic redirection

---

### 👨‍💼 Admin Panel

* 📊 Dashboard with system-wide analytics
* 👥 User Management (CRUD + role assignment)
* 📚 Course Management (videos + quizzes)
* 🗂️ Category Management
* 👨‍👩‍👧 Team Management (assign users & courses)
* 📈 Advanced Analytics (users, courses, teams)

---

### 🎓 Student Portal

* 📊 Personalized dashboard with progress tracking
* 📖 Course catalog with search & filtering
* 🎥 Video-based learning with progress tracking
* 📝 Quizzes & final assessments
* 📈 Performance analytics

---

### 📹 Video Learning System

* Video upload with duration detection (MoviePy)
* Watch-time tracking
* Sequential progression control
* Completion validation before quizzes

---

### 📝 Quizzes & Assessments

* Per-video quizzes + final exams
* Multiple-choice questions
* Configurable passing scores
* Attempt history & score tracking

---

### 👥 Team-Based Learning

* Create and manage teams
* Assign courses to teams
* Team-specific course visibility
* Team performance comparison

---

## 🛠️ Tech Stack

| Layer    | Technology                                       |
| -------- | ------------------------------------------------ |
| Frontend | React 19, Material UI (MUI), React Router, Axios |
| Backend  | Django 5, Django REST Framework                  |
| Auth     | JWT (SimpleJWT)                                  |
| Database | SQLite (Development)                             |
| Media    | MoviePy (Video processing)                       |

---



---

## ⚙️ Installation & Setup

### 🔹 Prerequisites

* Python 3.10+
* Node.js 18+
* npm
* pip

---

### 🔹 Backend Setup (Django)

```bash
cd lms_project

python -m venv venv

# Activate environment
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate

pip install django djangorestframework djangorestframework-simplejwt django-cors-headers moviepy

python manage.py makemigrations
python manage.py migrate

python manage.py createsuperuser

python manage.py runserver
```

👉 Backend runs at: **http://localhost:8000/api/**

---

### 🔹 Frontend Setup (React)

```bash
cd lms-frontend

npm install
npm start
```

👉 Frontend runs at: **http://localhost:3000**

---

## 🔌 API Overview

### Authentication

* `POST /api/token/` → Get JWT tokens
* `POST /api/token/refresh/` → Refresh token

### Courses

* `GET /api/courses/` → List courses
* `POST /api/courses/` → Create course
* `POST /api/courses/{id}/enroll/` → Enroll

### Videos

* `POST /api/videos/{id}/watch/` → Update progress
* `POST /api/videos/{id}/mark_complete/` → Complete video

### Quizzes

* `POST /api/quizzes/{id}/attempt/` → Submit quiz

### Teams

* `POST /api/teams/` → Create team
* `PUT /api/teams/{id}/assign_courses/` → Assign courses

---

## 📊 Data Model Overview

```text
User ─── Enrollment ─── Course ─── Category
  │                        │
  │                        ├── Video ─── Quiz ─── Question
  │
  ├── Team
  ├── QuizAttempt
  └── VideoProgress
```

---

## ⚙️ Configuration

### Environment Variables

* `SECRET_KEY`
* `DEBUG`
* `ALLOWED_HOSTS`
* `CORS_ALLOWED_ORIGINS`

### JWT Settings

* Access Token: 60 minutes
* Refresh Token: 1 day
* Token Rotation: Enabled

---


## 🎯 Future Improvements

* 💳 Payment Integration
* 📱 Mobile App version
* 🤖 AI-based course recommendations
* 💬 Discussion forum / chat system
* ☁️ Cloud deployment (AWS / Docker)

---

## 👨‍💻 Contributors

* **Akash**
* (Your teammate name)

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 📬 Contact

* GitHub: https://github.com/akashG-11

---

⭐ If you found this useful, consider giving it a star!
