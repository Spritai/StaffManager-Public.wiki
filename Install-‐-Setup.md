
<img width="912" height="344" alt="Screenshot 2025-09-01 143417" src="https://github.com/user-attachments/assets/e85c25bc-1e69-4d20-bacb-78afd4996263" />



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
- Ensure all files are intact, including `install.php` and `.env`.

---

### 2. Create a database

`https://sql.sh/cours/create-database`
- Using phpMyAdmin or MySQL CLI, create a new database. 

Example:

```sql
CREATE DATABASE staffmanager CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
````

# Configuring the `.env` File

After installing the database and initializing the site with `install.php`, you need to configure the `.env` file to connect the application to your database.

### 3. Config .env file for your DB

The `.env` file is located in the root directory of your project:


