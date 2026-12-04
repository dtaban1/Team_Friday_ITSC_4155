# OnTrack — Setup Guide

OnTrack is a habit tracking and personal planning web application built with React, Vite, Express, Node.js, and MySQL for ITSC 4155.

For instructions on using the application, see the [User Guide](README_USE.md).

## Team Friday

| Role | Team member |
| --- | --- |
| Scrum Master | Stephen Johnson |
| Product Owner | Michael Taillon |
| Developers | David Taban, Prahlad Rai |

## 1. Prerequisites

- [Node.js](https://nodejs.org/) (22.12+ on the 22.x line, or a newer supported LTS release) and npm
- [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) (MySQL 8.0.16 or newer)
- A web browser and a terminal (VS Code is optional)

Verify the installations:

```bash
node -v
npm -v
mysql --version
```

## 2. Open the project

Download or clone the repository, extract it if necessary, and open the project root in a terminal. The root contains `package.json`, `database.sql`, `src/`, and `server/`.

## 3. Set up MySQL

Start your local MySQL service. From the project root, connect using your local MySQL credentials:

```bash
mysql -u root -p
```

Enter your MySQL password, then run these commands in the MySQL prompt:

```sql
SOURCE database.sql;
USE ontrack_db;
SHOW TABLES;
EXIT;
```

Alternatively, open and execute `database.sql` in MySQL Workbench. This creates the database and tables for accounts, habits, schedules, tasks, goals, events, rewards, points, achievements, notifications, and targets.

Each local installation has its own database. Accounts and progress are not shared between teammates' computers.

## 4. Configure the backend

Create a file named `.env` inside the `server/` folder (`server/.env`). The repository does not include an environment template. Paste the following and replace the database password and session secret with your own values:

```dotenv
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=ontrack_db
PORT=5000
CLIENT_URL=http://localhost:5173
SESSION_SECRET=replace_with_a_long_random_secret
```

Use the default MySQL port for this setup; the startup schema migration connects using the default port even if `DB_PORT` is changed. Keep `CLIENT_URL` equal to the exact frontend origin, without a trailing slash.

Never commit `.env` files or share credentials. The existing `.gitignore` excludes them.

## 5. Install dependencies

From the project root:

```bash
npm ci
npm ci --prefix server
```

These commands install both the frontend and backend dependencies using the included lockfiles. If PowerShell blocks `npm.ps1`, use `npm.cmd` in place of `npm` throughout this guide.

## 6. Start the application

Open two terminals in the project root and keep both running.

**Terminal 1 — Backend**

```bash
npm run dev --prefix server
```

Expected address: `http://localhost:5000`

**Terminal 2 — Frontend**

```bash
npm run dev
```

Open <http://localhost:5173> in your browser. If Vite chooses a different port, update `CLIENT_URL` in `server/.env` and restart the backend.

If you change the backend port, update `PORT` in `server/.env` and create a separate `.env` file in the project root containing the matching API address, for example:

```dotenv
VITE_API_URL=http://localhost:5001
```

Restart both servers after changing configuration. Use Ctrl+C in each terminal to stop them.

## 7. Verify the installation

1. Open <http://localhost:5000/api/health>. A working database connection returns `{"ok":true}`.
2. Open the frontend and create an account.
3. Log in, open the dashboard, enter a habit value, and click **Save habits**.
4. Refresh the page and verify the entry remains saved.

To run the backend tests and check the frontend production build, use:

```bash
npm test --prefix server
npm run build
```

## Updating an older database

Skip this section for a fresh installation. Back up existing data before applying migrations. Stop the backend, connect to MySQL from the project root, and select `ontrack_db`.

| Migration in `server/` | When needed |
| --- | --- |
| `migrate_habit_management.sql` | Only if the old `custom_habits` table lacks `is_active`. Run once. |
| `migrate_habit_history.sql` | For older accounts that lack schedule history; backfills available historical information. |
| `migrate_habit_streaks.sql` | Adds `weekdays_mask` to schedule periods; startup normally adds it automatically. Do not run it if the column exists. |
| `migrate_rewards.sql` | Creates reward tables if missing; safe to repeat. |
| `migrate_habit_targets.sql` | Creates target tables if missing; safe to repeat. |

Inspect the existing schema first. Apply the habit-management migration if needed before refreshing `database.sql`; then apply any required history migration. Startup runs `database.sql` and adds missing profile and weekday columns. Older schedules cannot always be reconstructed exactly. Do not drop the database just to update it.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| `node`, `npm`, or `mysql` not recognized | Install the required software, add its executable folder to PATH if necessary, and reopen the terminal. |
| Database connection failed | Check that MySQL is running and `server/.env` contains the correct host, username, password, and database. |
| `Database update skipped` | Check the backend terminal for the migration error; the server may start even when schema setup fails. |
| Frontend cannot connect or login fails | Confirm both servers are running, check the API health endpoint, and verify `CLIENT_URL` and `VITE_API_URL`. |
| Port already in use | Stop the conflicting process or adjust the application ports and configuration. |
| Missing tables or columns | Follow the database setup or older database migration instructions above. |

## Project structure

```text
├── database.sql       # MySQL schema
├── public/            # Static assets
├── src/               # React pages, components, and styles
├── server/            # Express API, migrations, and tests
├── package.json       # Frontend scripts and dependencies
├── README.md          # Setup guide
└── README_USE.md      # User guide
```
