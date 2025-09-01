# Initializing StaffManager with `install.php`

The `install.php` file helps set up the database and create the initial configuration for StaffManager. This is a one-time process required before using the application.

---

## Requirements

Make sure your environment meets the following:

- **Web server:** Apache, Nginx, or built-in PHP server  
- **PHP:** Version 8 or higher  
- **Database:** MySQL or MariaDB  
- **Composer:** For PHP dependencies  
- **Writable directories:** Make sure the project folder is writable for configuration files

---

## Steps

### 1. Place the project

- Copy the `StaffManager` project to your web server folder (e.g., `htdocs` for XAMPP).  
- Ensure all files are intact, including `install.php` and `.env.example`.

---

### 2. Create a database

- Using phpMyAdmin or MySQL CLI, create a new database. Example:



```sql
CREATE DATABASE staffmanager CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci; ```


<img width="912" height="344" alt="Screenshot 2025-09-01 143417" src="https://github.com/user-attachments/assets/be4be552-5bef-4907-9263-1b99776e4b15" />

