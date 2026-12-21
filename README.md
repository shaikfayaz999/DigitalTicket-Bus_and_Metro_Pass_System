# DigitalTicket – Bus & Metro Pass Management System

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Project](https://img.shields.io/badge/Project-Full%20Stack-blue)
![Status](https://img.shields.io/badge/Status-Academic%20Prototype-orange)

## Overview

DigitalTicket is a full-stack web application designed to digitize the process of applying for, managing, approving, and issuing bus and metro travel passes.

The system provides a centralized platform where students and general passengers can submit pass applications, administrators can review requests and manage fare prices, and conductors can maintain operational travel records.

Approved applications are converted into digital passes containing QR codes and validity information, reducing dependence on traditional paper-based travel passes.

## Problem Statement

Traditional public transportation pass systems often involve manual paperwork, physical visits to ticket counters, lengthy approval procedures, and difficulties in managing passenger records.

DigitalTicket addresses these challenges by providing a web-based platform that brings pass applications, administrative approvals, fare management, and digital ticket generation into a single system.

## Project Objectives

- Digitize bus and metro pass applications.
- Reduce manual paperwork and administrative effort.
- Provide separate interfaces for passengers, administrators, and conductors.
- Support different travel pass categories and validity periods.
- Generate QR-based digital passes automatically after approval.
- Maintain centralized application and transaction records.
- Improve the accessibility of public transportation pass services.

## Key Features

### Passenger Module

- User registration and login.
- Dedicated passenger dashboard.
- Apply for general and student bus passes.
- Apply for general and student metro passes.
- Upload photographs and required student identification documents.
- View submitted applications and transaction records.
- Track application approval and rejection status.
- Access approved digital travel passes.
- View active passes based on validity information.

### Administrator Module

- Dedicated administrator dashboard.
- View pending, approved, and rejected applications.
- Review passenger information and uploaded documents.
- Approve or reject travel pass applications.
- Provide remarks for rejected applications.
- Automatically calculate pass validity.
- Generate QR codes for approved passes.
- Manage and update fare prices.

### Conductor Module

- Dedicated conductor dashboard.
- Record bus numbers, city information, and travel dates.
- View previously submitted operational records.
- Camera interface intended for QR-code scanning.

Complete QR decoding and server-side pass verification remain future enhancements.

## Supported Pass Categories

| Passenger Category | Transport Type |
|---|---|
| General Passenger | Bus Pass |
| General Passenger | Metro Pass |
| Student | Bus Pass |
| Student | Metro Pass |

## Pass Validity Options

| Pass Type | Validity |
|---|---|
| Monthly | 30 Days |
| Quarterly | 90 Days |
| Half-Yearly | 180 Days |

The validity period is calculated automatically when an application is approved.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap |
| Backend | Python, Flask |
| Database | MongoDB |
| Database Connectivity | PyMongo |
| Authentication | Flask Sessions |
| Password Hashing | bcrypt |
| File and Image Storage | MongoDB GridFS |
| QR Code Generation | Python qrcode Library |
| Image Processing | Pillow |
| Template Engine | Jinja2 |
| Version Control | Git and GitHub |

## System Architecture

```mermaid
flowchart TD
    A[Passenger] --> D[Web Application]
    B[Administrator] --> D
    C[Conductor] --> D

    D --> E[Flask Backend]

    E --> F[Authentication]
    E --> G[Pass Application Management]
    E --> H[Approval and Fare Management]
    E --> I[QR Code Generation]
    E --> J[Conductor Records]

    F --> K[(MongoDB)]
    G --> K
    H --> K
    I --> L[MongoDB GridFS]
    J --> K
```

## Application Workflow

```mermaid
flowchart TD
    A[Passenger Registration] --> B[Login]
    B --> C[Select Pass Category]
    C --> D[Complete Application Form]
    D --> E[Upload Required Documents]
    E --> F[Submit Application]
    F --> G[Pending Status]
    G --> H[Administrator Review]
    H --> I{Application Approved?}
    I -->|Yes| J[Calculate Pass Validity]
    J --> K[Generate QR Code]
    K --> L[Digital Pass Issued]
    I -->|No| M[Rejected with Remarks]
```

## Database Design

The application uses MongoDB to store user accounts, pass applications, fare information, conductor records, and uploaded files.

| Collection | Purpose |
|---|---|
| `signup_data` | User account details and hashed passwords |
| `generalBusPass_details` | General bus pass applications |
| `generalMetroPass_details` | General metro pass applications |
| `studentBusPass_details` | Student bus pass applications |
| `studentMetroPass_details` | Student metro pass applications |
| `conductor_details` | Conductor operational records |
| `fare_prices` | Travel pass fare information |
| `fs.files` | Uploaded file and QR-code metadata |
| `fs.chunks` | Binary file storage through GridFS |

## Project Structure

```text
DigitalTicket-Bus_and_Metro_Pass_System/
│
├── app.py                       # Flask backend and application logic
├── qr.png                       # QR-code image
│
├── static/
│   ├── css/                     # Bootstrap and custom stylesheets
│   ├── js/                      # JavaScript and Bootstrap scripts
│   └── image.jpg                # Application image asset
│
├── templates/
│   ├── index.html               # Landing page
│   ├── header.html              # Shared header
│   ├── signup.html              # User registration
│   ├── login.html               # Authentication page
│   ├── user_login.html          # Passenger dashboard
│   ├── admin_login.html         # Administrator dashboard
│   ├── admin_detail.html        # Application review page
│   ├── conductor_login.html     # Conductor dashboard
│   ├── fare_prices.html         # Fare management
│   ├── view_tickets.html        # Active digital passes
│   ├── view_transactions.html   # Application history
│   └── card_template.html       # Digital pass design
│
└── README.md                    # Project documentation
```

## Local Installation and Setup

### Prerequisites

- Python 3
- MongoDB Community Server
- Git
- A web browser
- VS Code or another Python-supported IDE

### Step 1: Clone the Repository

```bash
git clone https://github.com/shaikfayaz999/DigitalTicket-Bus_and_Metro_Pass_System.git
```

```bash
cd DigitalTicket-Bus_and_Metro_Pass_System
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### Step 3: Install Required Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure MongoDB

Install MongoDB and ensure the database service is running.

The application currently uses the following local connection:

```text
mongodb://localhost:27017/
```

Database name:

```text
digital_ticket
```

MongoDB automatically creates the database and collections when records are inserted.

For fare management, initial fare records must be added to the `fare_prices` collection with the following fields:

- `user_type`
- `monthly`
- `quarterly`
- `half_yearly`

### Step 5: Set the session key and run the application

Set a private key in the terminal that launches Flask. For local development, generate a fresh key with Python:

```bash
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
```

In Windows PowerShell:

```powershell
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
```

For deployment, store a persistent key in the hosting provider's secret settings. If you deployed with the former hardcoded key, replace it before serving traffic; existing signed-in sessions will be reset.

```bash
python app.py
```

### Step 6: Access the Application

Open the following URL in your browser:

```text
http://localhost:5000
```

## Application Modules

| Module | Functionality |
|---|---|
| Authentication | Registration, login, password hashing |
| Passenger Management | Passenger and student information |
| Pass Management | Bus and metro pass applications |
| Document Management | Photograph and student ID storage |
| Administration | Application review, approval and rejection |
| Fare Management | View and update travel pass prices |
| QR Generation | Generate QR codes for approved passes |
| Ticket Management | Display approved and active travel passes |
| Transaction History | View previously submitted applications |
| Conductor Management | Record bus and travel information |

## Security Features and Limitations

The application implements:

- Password hashing using bcrypt.
- Session-based authentication.
- Separate interfaces for different user roles.
- Application approval and rejection tracking.
- Pass validity filtering.

The current version is an academic prototype and requires additional security improvements before production deployment.

Recommended improvements include:

- Enforce server-side role-based authorization on all protected routes.
- Restrict administrator and conductor account registration.
- Store secrets using environment variables.
- Disable Flask debug mode in production.
- Introduce stronger input and file upload validation.
- Protect sensitive passenger information.
- Add CSRF protection.
- Implement secure server-side QR verification.

Use fictional passenger and identification data when testing the application.

## Current Limitations

- Payment mode is recorded, but a live payment gateway is not integrated.
- The conductor QR scanner currently provides camera access rather than complete QR verification.
- The application uses a locally configured MongoDB database by default.
- Additional authorization and privacy controls are required for production use.

## Future Enhancements

- Integrate an online payment gateway.
- Implement complete QR-code scanning and real-time pass verification.
- Add tamper-resistant digital passes.
- Introduce automated expiry and renewal notifications.
- Implement email and SMS notifications.
- Add route-based fare calculation.
- Develop a dedicated Android mobile application.
- Introduce administrative analytics and reporting.
- Support cloud database integration.
- Implement automated testing and CI/CD pipelines.
- Deploy a production-ready version with enhanced security.

## Skills Demonstrated

- Full-stack web application development.
- Python backend development using Flask.
- NoSQL database integration using MongoDB.
- HTML, CSS, JavaScript, and Bootstrap.
- User authentication and password hashing.
- Multi-role application design.
- Database CRUD operations.
- File upload and storage using GridFS.
- QR-code generation.
- Application workflow and approval management.
- Git and GitHub version control.

## Project Information

| Field | Details |
|---|---|
| Project Name | DigitalTicket |
| Domain | Public Transportation Management |
| Project Type | Full-Stack Web Application |
| Backend | Python Flask |
| Database | MongoDB |
| Repository | GitHub |
| Development Status | Academic Prototype |

## Developer

**Shaik Fayaz**

Computer Science and Engineering (IDP)  
Jawaharlal Nehru Technological University Hyderabad (JNTUH)

- GitHub: [@shaikfayaz999](https://github.com/shaikfayaz999)
- Project Repository: [DigitalTicket](https://github.com/shaikfayaz999/DigitalTicket-Bus_and_Metro_Pass_System)

## Acknowledgements

This project was developed to explore practical software solutions for digital public transportation services and to demonstrate full-stack web development concepts.

---

If you find this project useful, consider giving the repository a star.
