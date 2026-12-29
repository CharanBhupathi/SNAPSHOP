# SNAPSHOP – E-Commerce Web Application

SNAPSHOP is a full-stack e-commerce web application built with Flask and MySQL. It provides a storefront interface alongside backend APIs for managing users, products, categories, shopping carts, orders, delivery records, and payment records.

## Tech Stack

- **Backend:** Python, Flask
- **Database:** MySQL, SQLAlchemy, Flask-SQLAlchemy
- **Database Connectivity:** PyMySQL
- **Database Management:** Flask-Migrate, Alembic
- **Frontend:** HTML, CSS, JavaScript
- **Templating:** Jinja2
- **Version Control:** Git, GitHub

## Features

- User registration and login
- Product and category management
- Product filtering by category
- Shopping cart management and cart synchronization
- Order creation and management
- Delivery record management
- Payment record management
- REST-style API endpoints
- Database interaction through SQLAlchemy ORM

## Architecture

The backend follows a layered structure that separates API routing, request handling, business logic, and database models.

```text
Client / Frontend
       |
       v
    Routes
       |
       v
  Controllers
       |
       v
   Services
       |
       v
    Models
       |
       v
  MySQL Database
```

## Project Structure

```text
SNAPSHOP/
├── EAPP/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── static/
│   │   ├── css/
│   │   ├── images/
│   │   └── js/
│   ├── templates/
│   ├── config.py
│   ├── app_runner.py
│   └── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/CharanBhupathi/SNAPSHOP.git
cd SNAPSHOP
```

### 2. Create and activate a virtual environment

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r EAPP/requirements.txt
```

### 4. Configure the database

SNAPSHOP uses MySQL. Create and configure the database with the required application tables.

Set the database connection string using the `DATABASE_URL` environment variable:

```bash
export DATABASE_URL="mysql+pymysql://USERNAME:PASSWORD@localhost:3306/ECMS"
```

Replace the placeholders with your local MySQL credentials. Do not commit database credentials to GitHub.

### 5. Run the application

From the repository root:

```bash
python -m EAPP.app_runner
```

The Flask development server will start. Open the local address displayed in your terminal.

## API Modules

| Module | Functionality |
|---|---|
| Users | Registration, login, user retrieval |
| Products | Product management and category filtering |
| Categories | Category management |
| Cart | Cart creation, retrieval, updates and synchronization |
| Orders | Order management |
| Delivery | Delivery record management |
| Payments | Payment record management |

## Database

The application uses MySQL with SQLAlchemy ORM for database operations. Its database includes tables for users, products, categories, carts, orders, delivery, and payments.

## Notes

- A configured MySQL database with the required tables is needed to run the application.
- The application is intended to run locally using Flask's development server.
- Payment functionality represents application-level payment record management; it does not imply integration with a live payment gateway.

---

**SNAPSHOP** – A full-stack project exploring e-commerce application development, REST API design, and relational database management.