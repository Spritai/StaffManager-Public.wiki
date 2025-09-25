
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

- You have to go to Discord to get your **license** (https://discord.gg/SaY7NEHTSj)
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


### 3. Config .env file for your DB


After installing the database and initializing the site with `install.php`, you need to configure the `.env` file to connect the application to your database.

The `.env` file is located in the root directory of your project:




# .ENV file configuration

````
DB_HOST=localhost          # Database host
DB_USER=root               # Database username
DB_PASS=                   # Database password
DB_NAME=staffmanager       # Name of the database to connect to

# Admin credentials for creating/managing users
# To access the user creation page, go here --> yourdomain.net/admin/login-create-user.php

ADMIN_USER=admin           # Default admin username
ADMIN_PASS=admin           # Default admin password

# ⚠️ Security warning: Change the admin password before using in production!

# Application default language
# Supported languages: ['en', 'fr', 'es', 'tr', 'it', 'ru']

DEFAULT_LANG=en            # Default language for the application

# You need to create a Discord bot and retrieve its token

DISCORD_BOT_TOKEN=

# API KEY

# The API key was normally sent by the discord bot when you purchased staff-manager.
# Don't worry if the bot is down, when it is operational, it will give you the license.
# If you have a problem with a license you can open a ticket on discord. (https://discord.gg/2AG8SUkgh5)
#If you encounter any bugs, please feel free to submit them to Discord.
#Please bear with me and do not spam me with a ticket.

API_KEY=324acdac4725425e9a72ed017b9b58b5


# Config MISC

# If you enable this setting, the grade colors will be displayed in the hierarchy page.

ENABLE_RANK_COLORS=true


````

# Create a first user

go to --> `StaffManager/admin/login-create-user.php`

<img width="596" height="346" alt="image" src="https://github.com/user-attachments/assets/8ef112e9-abe8-4e0f-bb19-6a988c4a9800" />

Default ID ----> user: admin ; password: admin

<img width="700" height="574" alt="image" src="https://github.com/user-attachments/assets/5ad1d520-4d14-4868-8cbd-c2509f7aa243" />

Now you have access to the form to **create users**.
There are three different users. **The first** is the one that only has permissions to **create profiles**, etc.
The **admin**, which allows you to delete staff profiles.
And the **Superadmin**, who is generally the one who installs and configures the site.

_So for the person who creates the site you have to check both, admin and superadmin_


# Global site configurations

### Ranks Config
<img width="585" height="306" alt="image" src="https://github.com/user-attachments/assets/b06a6162-bea1-4f20-a048-bb5df0a23452" />
_The rank configuration allows you to modify or add the ranks that are present on your server._

### Services Config
<img width="581" height="213" alt="image" src="https://github.com/user-attachments/assets/c66702ea-1f0e-49af-810a-6163f44f99bc" />
The service configuration allows you to differentiate staff from one server to another.
For example, if you have two servers with two different themes (in Minecraft: Skyblock, Survival), then in the service configuration you can set Skyblock and Survival.
The service color scheme is currently useless.

_**Multi-server management is not yet supported. It will come in future updates.**_

### Adverts Config
<img width="581" height="315" alt="image" src="https://github.com/user-attachments/assets/d17741b6-d962-4850-a872-346d193f84f2" />

As for the configuration of warnings, it allows you to set up a table of sanctions, to avoid abusive sanctions.
The warning time allows for the implementation of an active warning system that allows you to know if a staff member has an active warning.


### Saves

<img width="577" height="123" alt="image" src="https://github.com/user-attachments/assets/957533a5-9fe5-488d-9cee-485a88900bac" />

As the name suggests, it allows you to download the site database, so that you can transfer the data if you change host.




# Additional information

- The site is translated into several languages, but some elements may be omitted.
- For any questions or bugs, you can go to discord (https://discord.gg/2AG8SUkgh5).
- The API key system was implemented to prevent the site from being cracked with just the data files.
- The SaaS version will be available based on demand. People who own the paid source code version will be able to access the SaaS version.