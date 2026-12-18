Scholarship Management System

A full-stack, role-based web application built with Python (Flask) and SQLite that streamlines the entire scholarship lifecycle—connecting Students, Scholarship Founders, and Administrators on a single, unified platform.

Features

Student Portal

Account & Profile Management: Register, log in, update personal and academic details, upload a profile photo, and securely save banking information for disbursements.

Browse & Apply: Discover available scholarships, view eligibility details, and submit applications with supporting documents.

Application Tracking: Monitor application statuses in real time (Draft → Submitted → Under Review → Approved / Rejected → Disbursed).

Notifications: Receive real-time updates on application status changes and important alerts.

Founder Portal

Dedicated Onboarding: Register and manage a scholarship founder account (register_founder.html).

Create Scholarships: Propose and launch new scholarship programs via a dedicated creation workflow (founder_new.html).

Dashboard & Tracking: View created scholarships, monitor status, and track applicant engagement (founder_dashboard.html, founder_view.html).

Admin Portal

Analytics Dashboard: High-level overview of total applications, pending reviews, active scholarships, and disbursement metrics.

Application Review: Inspect submitted applications, review uploaded documents, score candidates, and update statuses (admin_review.html).

Founder & Scholarship Management: Approve or manage registered founders (admin_founders.html) and oversee all scholarships (admin_scholarships.html).

Mail & Communication: Send updates and communications directly from the admin mail console (admin_mail.html).

Project Structure

scholarship-system/
├── app.py                     # Main Flask application, routes, auth & business logic
├── reset_data.py              # Utility script to reset the SQLite database & seed data
├── requirements.txt           # Python dependencies
├── .env.example               # Template for environment variables
├── scholarship.db             # SQLite database
├── uploads/                   # Uploaded documents and user files
│   └── photos/                # User profile photos
├── static/
│   ├── css/
│   │   ├── style.css          # Core application styles
│   │   └── login.css          # Authentication page styles
│   └── js/
│       └── login.js           # Client-side auth interactions
└── templates/
    ├── base.html              # Shared layout template
    ├── _macros.html           # Reusable Jinja2 macros
    ├── _photo_card.html       # Profile photo card component
    ├── _profile_bank.html     # Bank details partial
    ├── _profile_fields.html   # Personal & academic profile fields partial
    ├── login.html             # Login page
    ├── register.html          # Student registration page
    ├── register_founder.html  # Founder registration page
    ├── account.html           # Account settings
    ├── profile.html           # User profile view/edit
    ├── dashboard.html         # Student dashboard
    ├── scholarship.html       # Scholarship details & apply view
    ├── applications.html      # Student applications list
    ├── notifications.html     # User notifications center
    ├── founder_dashboard.html # Founder dashboard
    ├── founder_new.html       # Create new scholarship form (Founder)
    ├── founder_view.html      # View founder scholarship details
    ├── admin_dashboard.html   # Admin overview dashboard
    ├── admin_applications.html# Admin applications table
    ├── admin_review.html      # Admin application review & scoring
    ├── admin_scholarships.html# Admin scholarship management
    ├── admin_founders.html    # Admin founder management
    └── admin_mail.html        # Admin mail/messaging center


Tech Stack

Backend: Python 3, Flask

Database: SQLite (scholarship.db)

Frontend: HTML5, CSS3, JavaScript (ES6), Jinja2 Templating

Storage: Local filesystem (uploads/ and uploads/photos/)

Getting Started

1. Prerequisites

Python 3.8 or higher

pip (Python package manager)

2. Clone & Navigate

cd scholarship-system


3. Create a Virtual Environment (Recommended)

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate


4. Install Dependencies

pip install -r requirements.txt


5. Configure Environment Variables

Copy .env.example to .env and fill in your configuration values (such as secret keys and mail server credentials if applicable):

cp .env.example .env


6. (Optional) Reset Database

To start fresh or reset sample data, run:

python reset_data.py


7. Run the Application

python app.py


Open your browser and navigate to http://127.0.0.1:5000.

Security & Role-Based Access Control

Session-Based Authentication: Protected routes require authenticated sessions.

Role Separation: Strict access boundaries between Students, Founders, and Administrators.

Environment Configuration: Sensitive settings are kept out of source control via .env.

Future Roadmap

AI-powered scholarship eligibility matching

Automated document verification and OCR parsing

Direct bank/payment gateway integration for automated fund disbursement

Cloud storage migration (e.g., AWS S3) for uploaded documents and photos

PostgreSQL support for high-concurrency production deployments

License

This project is intended for educational and hackathon demonstration purposes.
