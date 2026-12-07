# BlackBOX Clipboard

**Share text, code, links, images and files between devices and people in real time, with expiring items and notifications.**

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)

---

## About

**BlackBOX Clipboard** is a web application for shared clipboards. Create a clipboard (public or private), add snippets to it (text, code, links, images or files), and everyone with access sees new entries live. Each clipboard has a short 5-character **share code** that lets you open it quickly from another device.

The app is written in plain PHP (no framework) with its own router, a repository and service layer, a MySQL database with migrations, and is ready to run with Docker or XAMPP. The user interface is in Bulgarian.

## Features

**Clipboards**
- **Public and private** clipboards. Private ones are visible only to the owner and administrators.
- **Two modes:** `multi` (a stream of entries, the latest 50 are shown) and `single` (only the latest entry is kept, a new one replaces the old one).
- **Allowed resource types** per clipboard (text, code, link, image, file).
- Search, filtering by visibility and mode, and sorting by date or name on the home page.

**Items**
- **Automatic type detection:** text, code, link or image.
- Images and files submitted as `data:` URIs are stored on disk (`storage/uploads`) and served through `/file?id=...`.
- **Expiration (TTL)** for items. Expired items are cleaned up automatically and subscribers are notified.
- The schema also supports a view limit and one-time view (`max_views`, `one_time`), which the cleanup routine handles as well.

**Real-time updates and notifications**
- **Live sync** through periodic polling, so new entries appear without a page reload.
- **Subscriptions** to a clipboard with in-app and email (SMTP) notifications. Each user can toggle email notifications.
- **Share code** (5 characters, without easily confused symbols) to open a clipboard from the Share page.

**Users and security**
- Registration and login, passwords hashed with **bcrypt**, session ID regenerated on login.
- **Brute-force protection:** more than 5 failed attempts for a username and IP combination lock login for 10 minutes.
- Session cookies with `HttpOnly`, `Secure` and `SameSite=Strict` flags.
- PDO prepared statements (emulation disabled).
- **Roles:** `user` and `admin`. Admins see all clipboards, can delete other users' items, and have an **admin panel** with JSON export/import of the configuration (clipboards, resource types, allowed types).
- Profile page.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2, PDO, custom router (MVC-style structure) |
| Database | MySQL 8.0 (PHP migrations, `utf8mb4`) |
| Frontend | Server-rendered PHP views, CSS, vanilla JavaScript |
| Web server | Apache (`mod_rewrite`) |
| Containers | Docker, Docker Compose, phpMyAdmin |
| Email | SMTP (Resend by default) |

## Quick start

### Option 1: Docker (recommended)

```bash
# 1. Clone the repository
git clone https://github.com/MartiHr/BlackBOXClipboard.git
cd BlackBOXClipboard

# 2. Create your configuration
cp .env.example .env
# edit .env and set your own passwords

# 3. Start the containers
docker compose up -d

# 4. Run the database migrations
docker compose exec web php src/Database/migrate.php
```

Then open:

| Service | Address |
|---|---|
| Application | http://localhost:8000 |
| phpMyAdmin | http://localhost:8080 |
| MySQL | `localhost:${MYSQL_PORT}` |

Useful commands:

```bash
docker ps -a              # check that the containers are running
docker compose stop       # stop
docker compose start      # start again
docker compose down       # remove the containers
```

### Option 2: Local PHP

Requirements: PHP 8.2+ with `pdo_mysql` and `openssl`, and MySQL 8.

```bash
cp .env.example .env            # configure the database connection
php src/Database/migrate.php    # run migrations
php -S 0.0.0.0:8000 -t public   # start the built-in server
```

> If migrations fail, open `php.ini` and uncomment `extension=pdo_mysql`, `extension=openssl` and `extension_dir = "ext"`.
> The session cookie has the `Secure` flag, so when using plain HTTP, access the app via `localhost` (browsers treat it as a secure context) or set up HTTPS.

### Option 3: XAMPP (Windows)

Detailed steps are in [`HOW_TO_START_WITH_XAMPP.md`](HOW_TO_START_WITH_XAMPP.md) (in Bulgarian). In short:

1. Put the project under `C:\xampp\htdocs\...` and set `BASE_PATH` in `.env` to match the subfolder (e.g. `/wc26/project12/BlackBOXClipboard`).
2. Start **MySQL** from the XAMPP Control Panel and create the database:
   ```
   C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS blackbox_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   ```
3. Uncomment `extension=pdo_mysql`, `extension=openssl` and `extension_dir = "ext"` in `C:\xampp\php\php.ini`.
4. Run the migrations: `php src\Database\migrate.php`.
5. Start **Apache** and open the app in your browser.

## Configuration

Settings are read from the `.env` file in the project root (see `.env.example`).

| Variable | Description | Example |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | Root password of the MySQL container | `********` |
| `MYSQL_DATABASE` | Database name | `blackbox_db` |
| `MYSQL_USER` / `MYSQL_PASSWORD` | Database user and password | `myuser` / `********` |
| `MYSQL_PORT` | Port MySQL is published on | `3430` |
| `BASE_PATH` | Subfolder if the app is not served from the domain root; leave empty otherwise | `/blackbox` |
| `SMTP_HOST` / `SMTP_PORT` | SMTP server for email notifications | `smtp.resend.com` / `587` |
| `SMTP_USER` / `SMTP_PASS` | SMTP credentials (an API key for Resend) | `resend` / `re_xxx` |
| `MAIL_FROM` | Sender address | `onboarding@resend.dev` |

> **Never commit `.env` or publish API keys.** The file is listed in `.gitignore`.
> Emails are sent over an SSL connection (port 465 by default).

## Administrators

Grant admin rights from the command line:

```bash
php promote.php promote <username>   # make the user an administrator
php promote.php demote  <username>   # return the user to a regular account
```

With Docker: `docker compose exec web php promote.php promote <username>`.

## Main routes

| Method | Path | Description |
|---|---|---|
| GET | `/` | Home page with the list of clipboards |
| GET / POST | `/clipboard/create` | Create a clipboard |
| GET | `/clipboard?id=` | View a clipboard |
| GET / POST | `/clipboard/edit` | Edit a clipboard |
| POST | `/clipboard/item/create` | Add an item (JSON) |
| POST | `/clipboard/item/delete` | Delete an item |
| GET | `/clipboard/updates` | New items (polling) |
| GET / POST | `/clipboard/share` | Open a clipboard by share code |
| POST | `/clipboard/subscribe` | Subscribe / unsubscribe |
| GET | `/file?id=` | Serve an uploaded file |
| GET | `/notifications/poll`, `/notifications/list` | Notifications |
| POST | `/notifications/read` | Mark notifications as read |
| GET / POST | `/login`, `/register`; GET `/logout` | Authentication |
| GET | `/profile` | Profile |
| GET | `/admin`, `/admin/export`; POST `/admin/import` | Admin panel |

## Data model

The schema is built by 17 migrations in `src/Database/Migrations`:

```
users ─┬─< clipboards ─┬─< clipboard_share_items ──── clipboard_share_item_expirations
       │               ├─< clipboard_members
       │               ├─< clipboard_subscriptions
       │               ├─< clipboard_allowed_resource_types >── resource_types
       │               └─< clipboard_notifications
       └─< login_attempts (per IP + username)
```

`resource_types` is seeded with about 24 types (Plain Text, PHP, JavaScript, SQL, JSON, URL, JPEG/PNG/GIF/WEBP/SVG, PDF, CSV, Markdown, ZIP and more).

## Project structure

```
BlackBOXClipboard/
├── config/              # Env, app, database, mail and storage settings
├── docker/              # Apache configuration for the container
├── public/              # Entry point (index.php), Router, CSS and JS
│   └── assets/{css,js}
├── src/
│   ├── Auth/            # AuthService: login, roles, brute-force protection
│   ├── Controllers/     # Auth, Clipboard, Admin, Profile, Notification controllers
│   ├── Database/        # Migrator and migrations
│   ├── Mail/            # SMTP sending
│   ├── Repositories/    # Data access (PDO)
│   ├── Services/        # Business logic (ClipboardService)
│   └── Views/           # PHP templates
├── storage/uploads/     # Uploaded files and images
├── promote.php          # CLI tool for promoting admins
├── Dockerfile
└── docker-compose.yaml
```

## Known issues

- **Folder name casing.** The base `Controller.php` and `HomeController.php` live in `src/controllers/` (lowercase), while the other controllers and the router look for them in `src/Controllers/`. This works on Windows and macOS but fails on case-sensitive file systems such as Linux. Fix:
  ```bash
  git mv src/controllers/Controller.php src/Controllers/Controller.php
  git mv src/controllers/HomeController.php src/Controllers/HomeController.php
  ```
- Emails are sent over SSL port 465, and `SMTP_PORT` from `.env` is currently not used by `Mailer`.

## Contributing

Pull requests and ideas are welcome. For larger changes, please open an issue first.

## License

Distributed under the **GNU General Public License v3.0**. See [`LICENSE`](LICENSE).

## Legacy README:
1. docker compose up -d
2. docker ps -a (check if it is running)
3. docker compose stop/docker compose start
4. docker compose down (to remove the process)

run app

1. php -S 0.0.0.0:8000 -t public

migrations

0. Open php.ini and uncomment extension=pdo_mysql, extension=openssl, as well as extension_dir = "ext"
1. php src/Database/migrate.php


admin
php promote.php promote <username> — промотира потребител до admin.
php promote.php demote <username> — сваля до обикновен потреби
