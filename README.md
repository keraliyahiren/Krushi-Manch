# Krushi Manch

A PHP/MySQL agricultural information and services project. The repository contains a main website and several related modules for agricultural information, equipment rental, marketplace workflows, farm expense tracking, and communication.

## Repository map

```text
Krushi-Manch/
├── index.php                 # Main entry page
├── welcome.php               # Welcome/dashboard page
├── db.php                    # Main MySQL connection configuration
├── logout.php
├── style.css
├── fonts.css
├── partials/                 # Shared navigation and database include
├── Auth/                     # Login, registration, and profile pages
├── INFOHUB/                  # Crop and farming information pages
├── rental-service/           # Equipment rental catalogue and pages
├── marketplace/              # Marketplace pages, including admin/user areas
├── farm-expense-tracker/     # Farm expense entry and summary pages
├── RTC/                      # Chat/message module
├── EMI calculator/           # Standalone EMI calculator (HTML/CSS/JS)
├── image/                    # Project images
├── ADANI FONT/               # Font assets
├── Krushi-Manch PPT.pptx     # Project presentation
├── Krushi_Manch_Thesis.pdf   # Project thesis (PDF)
└── README.md
```

## Main modules

| Module | What it contains |
|---|---|
| Main website | Entry and welcome pages |
| `Auth/` | Login, registration, and profile-related pages |
| `INFOHUB/` | Crop details, crop diseases, crop management, farming tips, irrigation, pesticides, herbicides, and soil health pages |
| `rental-service/` | Equipment categories such as tractor, plough, cultivator, and harvester |
| `marketplace/` | Marketplace landing page and admin/user areas |
| `farm-expense-tracker/` | Expense entry and summary pages |
| `RTC/` | Chat interface and message endpoints |
| `EMI calculator/` | Standalone browser-based EMI calculator |

## Technology

- PHP for server-side pages and application logic
- MySQL / MySQLi for database access
- HTML, CSS, and JavaScript for user interfaces
- Apache/PHP local server environment such as XAMPP

## Run locally

### Prerequisites

- XAMPP or another environment with Apache, PHP, and MySQL
- A modern web browser
- Git (optional)

### 1. Clone the repository

```bash
git clone https://github.com/keraliyahiren/Krushi-Manch.git
cd Krushi-Manch
```

### 2. Configure Apache

For XAMPP, copy the repository into `C:\\xampp\\htdocs\\Krushi-Manch`, then start Apache and MySQL.

### 3. Configure MySQL

The root `db.php` currently connects to:

| Setting | Current local value |
|---|---|
| Host | `localhost` |
| Database | `krushi-manch` |
| Port | `3307` |
| Username | `root` |
| Password | Blank |

Change these values to match your local MySQL installation. Some modules contain their own database connection files, so review the relevant module's `db.php` before running it.

**Database schema:** No root-level SQL dump is included in the repository listing. Create/import the tables expected by the PHP code before using database-backed modules. Do not assume that creating an empty database is sufficient.

### 4. Open the application

With the folder located at `C:\\xampp\\htdocs\\Krushi-Manch`, visit:

```text
http://localhost/Krushi-Manch/
```

Open standalone modules through their own paths, for example `/EMI%20calculator/`. The exact route depends on the folder name and the module entry file.

## Project documentation

- [Project presentation](Krushi-Manch%20PPT.pptx)
- [Project thesis (PDF)](Krushi_Manch_Thesis.pdf)

## Development notes

- Preserve the existing directory names when navigating the project; several names contain spaces or mixed capitalization.
- The repository includes separate modules that may have separate database configuration and setup requirements.
- Verify each module locally before deployment.
- Replace local development database settings before deploying.
- Use prepared statements, server-side validation, output escaping, authentication checks, and CSRF protection before exposing database-backed forms to the internet.
- Keep real credentials and private configuration out of version control.

## Maintainer

**Hiren Keraliya**  
[GitHub](https://github.com/keraliyahiren) · [LinkedIn](https://linkedin.com/in/keraliyahiren/)
