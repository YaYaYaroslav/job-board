# 💼 Job Board

A web platform built with **Django** that connects job seekers with employers. Employers can post and manage job vacancies, while job seekers can search, filter, and apply for positions that match their skills.

---

## 📖 Overview

Job Board streamlines the hiring process by giving employers a simple way to publish openings and giving candidates a single place to discover and apply for jobs. The project is built on Django's MVC architecture and covers full CRUD functionality, authentication, and search/filtering.

---

## 🧩 Data Model

| Entity | Description | Key Fields |
|---|---|---|
| **User** | A registered account — employer or job seeker | `username`, `email`, `password`, `role`, profile info |
| **Company** | An employer / organization | `name`, `description`, `industry`, `website`, `logo` |
| **Job** | A job listing posted by an employer | `title`, `description`, `location`, `company`, `salary`, `created_at`, `owner` (FK → User) |
| **Application** | A job application submitted by a seeker | `job` (FK → Job), `applicant` (FK → User), `resume`, `cover_letter`, `status`, `applied_at` |
| **Skill** | A skill linked to a job or user | `name`, `description`, `proficiency_level` |
| **Category** | Industry/category used to classify jobs | `name`, `description` |
| **Location** | Geographic location of a job | `country`, `state`, `city`, `address` |

---

## ✨ Features

- 🔐 **Authentication** — user registration, login/logout, and role-based access (employer vs. job seeker)
- 🛠 **Full CRUD** — employers can create, update, and delete job vacancies
- 🔎 **Search & Filtering** — seekers and employers can search jobs by title, location, category, and other criteria
- 📄 **Applications** — seekers can apply with a resume and cover letter, and track application status
- 🏢 **Company Profiles** — employers manage company details, industry, and branding

---

## 🛠 Tech Stack

- **Backend:** Python, Django
- **Database:** Django ORM (SQLite by default; configurable for PostgreSQL)
- **Admin:** Django Admin interface for managing all entities

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YaYaYaroslav/job-board.git
cd job-board
```

### 2. Create and activate a virtual environment
```bash
python3 -m venv env
source env/bin/activate      # Windows: env\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Apply database migrations
```bash
python manage.py migrate
```

### 5. Create an admin account
```bash
python manage.py createsuperuser
```

### 6. Run the development server
```bash
python manage.py runserver
```

Open **http://localhost:8000** in your browser to start using the app, or **http://localhost:8000/admin** to manage data through the Django Admin panel.

---

## 📄 License

This project is open source and available for personal and educational use.
