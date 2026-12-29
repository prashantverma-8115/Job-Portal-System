# Job Portal System

Job Portal System is a web-based application developed using Python, Django and MySQL. It provides a platform where candidates can search and apply for jobs, while recruiters can post jobs and manage applications.

I developed this project to practice Django web development, database management and user authentication.

## Features

### Candidate

- Register and login as a candidate.
- Browse available job listings.
- Search jobs by title, company or location.
- Filter jobs by job type.
- View job details.
- Apply for jobs.
- View applied jobs and application status.

### Recruiter

- Register and login as a recruiter.
- Post new job openings.
- View posted jobs in the recruiter dashboard.
- View applications received for their jobs.
- Update application status (Pending, Accepted, Rejected).

## Technologies Used

- **Python:** Backend programming.
- **Django:** Web framework for application logic and backend development.
- **MySQL:** Database for storing users, jobs and applications.
- **PyMySQL:** MySQL database connectivity.
- **HTML5 & CSS3:** Frontend structure and styling.
- **Bootstrap 5:** Responsive user interface.
- **Git & GitHub:** Version control.

## Django Concepts Used

- MVT Architecture (Model, View, Template).
- Django Models and ORM.
- ModelForms and Form Validation.
- User Authentication (Login and Logout).
- Role-based access for Candidates and Recruiters.
- ForeignKey and OneToOne relationships.
- CRUD operations.
- URL Routing and Django Templates.
- Django Messages Framework.
- Database Migrations.

## Database

MySQL is used to store application data.

The project contains three main models:

- **Job:** Stores job title, company, location, salary, description and requirements.
- **UserProfile:** Stores user roles (Candidate and Recruiter).
- **JobApplication:** Stores job applications, application date and status.

Django ORM is used to interact with the database and manage relationships between users, jobs and applications.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/prashantverma-8115/Job-Portal-System.git
cd Job-Portal-System
```

### 2. Create and Activate Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install Required Packages

```bash
pip install -r requirements.txt
```

Configure your MySQL database credentials in the `.env` file before running the project.

### 4. Run Database Migrations

```bash
python manage.py migrate
```

### 5. Start the Development Server

```bash
python manage.py runserver
```

Open the following URL in your browser:

```text
http://127.0.0.1:8000/
```

## What I Learned

Through this project, I gained practical experience in Django development, MySQL database connectivity, user authentication, database relationships, job management and application status tracking.

## Author

**Prashant Verma**

GitHub: [prashantverma-8115](https://github.com/prashantverma-8115)
