# Job Portal System

A web-based Job Portal System developed using Python and Django. This platform connects job seekers with recruiters and makes the job application process easier.

## Project Overview

The Job Portal System allows candidates to search and apply for jobs, while recruiters can post job openings, manage applications, and update application statuses.

## Features

### Candidate Features
- User Registration and Login
- Browse Available Jobs
- Search Jobs
- View Job Details
- Apply for Jobs
- Track Application Status
- View My Applications

### Recruiter Features
- Recruiter Registration and Login
- Recruiter Dashboard
- Post New Jobs
- Manage Posted Jobs
- View Candidate Applications
- Update Application Status (Pending, Accepted, Rejected)

## Technologies Used

- **Backend:** Python, Django
- **Frontend:** HTML, CSS, Bootstrap
- **Database:** MySQL
- **Tools:** VS Code, Git, GitHub

## Project Structure

```text
Job-Portal-System/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── jobs/
│   ├── migrations/
│   ├── templates/
│   │   └── jobs/
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── manage.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/prashantverma-8115/Job-Portal-System.git
cd Job-Portal-System
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

Windows PowerShell:

```powershell
venv\Scripts\Activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory and configure your Django secret key and MySQL database credentials.

Do not upload the `.env` file to GitHub.

### 6. Run Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Start the Development Server

```bash
python manage.py runserver
```

Open your browser:

`http://127.0.0.1:8000/`

## Database

This project uses MySQL as its database. Django ORM is used to interact with the database and manage application data.

## Learning Outcomes

Through this project, I practiced:

- Django MVT Architecture
- Python Programming
- Django Models, Views and Templates
- CRUD Operations
- User Authentication
- Role-Based Access
- MySQL Database Integration
- Git and GitHub

**Prashant Verma**
GitHub: [prashantverma-8115](https://github.com/prashantverma-8115)
