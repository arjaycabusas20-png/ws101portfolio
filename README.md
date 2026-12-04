# Arjay Cabusas Portfolio

The original PHP portfolio is `index.php`; its session-based login and portfolio panels are preserved. The direct static portfolio is `index.html`. The PHP portfolio links to the working Student Record Management System at `wsad/index.php`; the static portfolio links to the visual-only GitHub Pages version at `wsad/index.html`. Both versions reuse the WSAD styling and local image assets.

The portfolio also includes an administrator area for managing users and project links.

## Run locally

With XAMPP installed, run this folder from PowerShell:

```powershell
& 'C:\xampp\php\php.exe' -S 127.0.0.1:8000
```

Open `http://127.0.0.1:8000/` for the original PHP portfolio, `http://127.0.0.1:8000/index.html` for the static portfolio, `http://127.0.0.1:8000/wsad/` for the full PHP system, or `http://127.0.0.1:8000/wsad/index.html` for its static visual preview.

## Student Record Management System

Student accounts are created from **Register student** on the WSAD site. Students can sign in with their student ID or email and their chosen password, view assignments, submit PDF/image/Word files up to 10 MB, and check grades and feedback. Administrators sign in separately through the main portfolio; student registration does not grant administrator access. Keep administrator credentials private.

The static `wsad/index.html` page is for appearance only: its demo sign-in and registration controls do not authenticate users or save accounts, assignments, uploads, grades, or reviews. GitHub Pages can display this preview, while students need the PHP/MySQL version to create accounts and sign in.

The WSAD student, student-profile, assignment, and submission tables are created automatically when the site connects to MySQL. Student profiles can store education details, biography, interests, skills, tools, portfolio links, and a private profile photo. Profile photos and activity files are stored outside the application's document root and served through access-checked endpoints. Ensure the PHP process can create and write to the directory beside its document root.

## MySQL database

`database.php` creates the `arjay_portfolio` database and portfolio tables when the PHP site connects to MySQL. The SQL setup file is also available for phpMyAdmin:

In XAMPP:

1. Open `http://localhost/phpmyadmin`.
2. Select **Import** and choose `database.sql`.
3. Select **Go**.
