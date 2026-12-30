<div align="center">

<img src="docs/banner.svg" alt="PlaceIITM" width="100%">

</div>

A campus placement portal with three kinds of users: **admin**, **company** and **student**. Built for the Modern Application Development I project (IIT Madras BS).

This is version 1, with server-rendered pages. The later version with a Vue front end is [PlaceIITM-v2](https://github.com/22f3002567/PlaceIITM-v2).

## How a placement happens

```mermaid
flowchart LR
    C[Company registers] --> A[Admin approves] --> D[Company posts a drive] --> A2[Admin approves] --> S[Student applies] --> R[Company shortlists and selects]
```

## Features

| Admin | Company | Student |
|---|---|---|
| Approve or reject companies and drives | Register and keep a profile | Register and build a profile |
| Blacklist and edit accounts | Create, edit and close drives | Upload a PDF resume |
| See all applications and charts | Change the status of applicants | Apply and follow applications |

## Screens

| Home | Admin dashboard |
|---|---|
| ![Home](docs/home.png) | ![Admin](docs/admin.png) |
| **Companies** | **Student dashboard** |
| ![Companies](docs/companies.png) | ![Student](docs/student.png) |

*All names in the screenshots are made up.*

## Run it

```bash
git clone https://github.com/22f3002567/PlaceIITM.git
cd PlaceIITM
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install flask flask-sqlalchemy flask-login matplotlib
python app.py
```

Open <http://127.0.0.1:5000>. For local use, the admin account is `siddharth@placeiitm.ac.in` with `Siddharth@300`. Choose **Admin** on the login page.

## Built with

Flask, SQLAlchemy, SQLite, Flask-Login, Jinja2, Bootstrap 5 and Matplotlib. Passwords are stored as salted PBKDF2 hashes. A database rule lets a student apply to a drive only once. Uploads are limited to PDF files of 5 MB.

The project report is in `Placement Portal System.pdf`.

## Known limits

A course project for local use: no CSRF protection, and the secret key and debug mode are development settings.

---

**Siddharth Sahu** · [GitHub](https://github.com/22f3002567)
