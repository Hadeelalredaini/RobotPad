# 🤖 Robot Control Pad

A simple web-based control panel for sending directional commands to a robot via a MySQL database. Built with vanilla HTML/JS on the frontend and PHP on the backend, hosted on InfinityFree. 🚀
<img width="796" height="1600" alt="WhatsApp Image 2026-08-05 at 9 21 50 AM" src="https://github.com/user-attachments/assets/3faca5c7-fdc6-4895-a969-75ba91cca042" />


## ⚙️ How It Works

1. 🖥️ The web page (`index.html`) displays five buttons: **forward**, **backward**, **left**, **right**, and **stop**.
2. 🖱️ Clicking a button sends a POST request to `update_command.php`, which maps the button name to a single-character code and updates a MySQL table.
3. 📡 The robot (or any external device) can poll `get_state.php` to read the current command and act on it.

## 📁 Project Structure

```
├── index.html            # Frontend control panel (UI + buttons)
├── db.php                # Database connection settings
├── update_command.php    # Receives button clicks, updates the DB
├── get_state.php         # Returns the current stored command as JSON
└── setup.sql             # SQL script to create the database table
```

## 🗄️ Database Schema

The app uses a single table, `robot_state`, with exactly one row (`id = 1`) that gets updated in place:

| Column       | Type      | Description                          |
|--------------|-----------|---------------------------------------|
| id           | INT       | Always `1` (primary key)              |
| command      | CHAR(1)   | Current command letter                |
| updated_at   | TIMESTAMP | Auto-updated on every change          |

### 🕹️ Command Mapping

| Button    | Stored Letter |
|-----------|----------------|
| forward   | f              |
| backward  | b              |
| left      | l              |
| right     | r              |
| stop      | S              |

## 🛠️ Setup

1. 🆕 **Create a MySQL database** on your hosting provider (InfinityFree or similar).
2. 📝 **Run `setup.sql`** in phpMyAdmin to create the `robot_state` table and seed it with the initial row (`id = 1`, `command = 'S'`).
3. 🔑 **Edit `db.php`** with your real database credentials:
   ```php
   $host = "your-host.infinityfree.com";
   $user = "your_username";
   $pass = "your_password";
   $dbname = "your_database_name";
   ```
4. ⬆️ **Upload all five files** (`db.php`, `update_command.php`, `get_state.php`, `index.html`, and optionally `setup.sql`) to the same folder inside `htdocs` via File Manager or FTP.
5. ✅ **Test it**: open the site in a browser, click any button, and confirm the status message updates below the buttons. You can also verify the change directly in phpMyAdmin with:
   ```sql
   SELECT * FROM robot_state;
   ```
