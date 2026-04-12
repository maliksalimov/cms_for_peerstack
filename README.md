# CMS for PeersTA/CM

A production-ready fork of the [Contest Management System (CMS)](https://github.com/cms-dev/cms) customised for the PeersTA/CM platform. Built on top of [preklis/cms-beu](https://github.com/preklis/cms-beu) — full credit and gratitude to **Preklis** for the foundational work this project is built upon.

---

## What This Fork Adds

On top of Preklis's cms-beu base, this fork introduces:

- **Redesigned admin panel** — guided creation forms for contests, tasks, users, and testcases with field-level hints, grouped sections, and clear calls-to-action instead of bare unstyled inputs.
- **Modern admin UI components** — card layouts, styled buttons, modern tables with hover states, empty-state messages, and a consistent design system throughout the admin interface.
- **Richer contest creation** — the "New Contest" form now accepts title, start/end times, timezone, allowed languages, and feature toggles at creation time rather than requiring a separate edit step.
- **Richer task creation** — the "New Task" form now accepts a title and sets default time/memory limits directly on the auto-created dataset.
- **Improved task management** — per-row reorder arrows on the contest tasks page replace the old floating radio-button approach.
- **Improved user management** — the contest users page shows participation status (hidden, unrestricted) and inline edit links.
- **Bulk testcase upload UX** — the ZIP upload form now includes concrete naming-convention examples and explanations for every option.
- **JavaScript / Node.js** submission language registered as a first-class entry point in `setup.py`.

### What Preklis's cms-beu Base Provides

- Refreshed contest UI with cleaner task pages and a friendlier submission workflow.
- Browser-based code editor for quick edits and resubmissions.
- Submission support for C, C++, Java, Python (CPython & PyPy), and JavaScript.
- Fork-specific styling, admin layout cleanup, and packaging updates.

---

## Supported Languages

| Language | Runtime |
|---|---|
| C | gcc (C11) |
| C++ | g++ (C++11 / 14 / 17 / 20) |
| Java | JDK |
| Python 3 | CPython |
| Python 3 | PyPy |
| JavaScript | Node.js |
| Pascal | fpc |
| C# | Mono |
| Haskell | ghc |
| PHP | php |
| Rust | rustc |

---

## Local Setup

### Prerequisites

- Python 3.9+ (tested on 3.14 — see the compatibility note at the bottom)
- PostgreSQL running locally
- A Python virtualenv at `.venv/` in the repo root

### 1. Create the virtualenv and install dependencies

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/pip install -e . --no-deps
```

### 2. Set up PostgreSQL

```bash
psql postgres -c "CREATE ROLE cmsuser WITH LOGIN PASSWORD 'cmspassword';"
psql postgres -c "CREATE DATABASE cmsdb OWNER cmsuser;"
psql cmsdb    -c "GRANT ALL ON SCHEMA public TO cmsuser;"
```

### 3. Create the config file

```bash
cp config/cms.conf.sample config/cms.conf
```

Open `config/cms.conf` and update the following fields:

```json
"database": "postgresql+psycopg2://cmsuser:cmspassword@localhost:5432/cmsdb",
"cmsuser": "<your-OS-username>",

"log_dir":   "<repo-root>/cms-run/log",
"cache_dir": "<repo-root>/cms-run/cache",
"data_dir":  "<repo-root>/cms-run/data",
"run_dir":   "<repo-root>/cms-run/run"
```

Create the runtime directories:

```bash
mkdir -p cms-run/{log,cache,data,run}
```

### 4. Initialise the database

```bash
export CMS_CONFIG=/path/to/repo/config/cms.conf
.venv/bin/cmsInitDB
```

### 5. Create the first admin account

```bash
.venv/bin/cmsAddAdmin admin
```

The command prints a generated password — save it.

### 6. Start the servers

```bash
export CMS_CONFIG=/path/to/repo/config/cms.conf

# Admin panel  →  http://localhost:8889
.venv/bin/cmsAdminWebServer &

# Contest interface  →  http://localhost:8888
# Replace 1 with the contest ID shown in the admin panel URL (/contest/1)
.venv/bin/cmsContestWebServer -c 1 0 &
```

| Interface | URL | Credentials |
|---|---|---|
| Admin panel | http://localhost:8889 | `admin` / password from step 5 |
| Contest UI | http://localhost:8888 | contestant username/password |

---

## Creating a Contest End-to-End

### 1. Create the contest

Admin panel → sidebar **"(new contest)"** → fill in Name, Title, Start/End times, Timezone, allowed languages, feature toggles → **Create Contest**.

### 2. Create a task

Sidebar → **"(new task)"** → fill in Name, Title, Time limit (seconds), Memory limit (MiB) → **Create Task**.

On the task page you can:

- Upload a PDF statement
- Configure the dataset: task type (Batch, Communication, etc.), score type, checker/manager files
- Add testcases individually or via a ZIP archive (see the bulk upload form for naming convention examples)

### 3. Add the task to the contest

Open the contest → sidebar **Tasks** → pick the task in the dropdown → **Add to Contest**. Use the arrow buttons to reorder.

### 4. Create a contestant

Sidebar → **"(new user)"** → fill in First name, Last name, Username, Password → **Create User**.

### 5. Add the contestant to the contest

Open the contest → sidebar **Users** → pick the user in the dropdown → **Add to Contest**.

### 6. Start the contest web server

```bash
.venv/bin/cmsContestWebServer -c <contest_id> 0 &
```

### 7. Test as a contestant

Open http://localhost:8888, log in with the contestant's credentials, open a task, and submit.

---

## CLI Reference

All commands require `CMS_CONFIG` to be exported.

```bash
# Add a user
.venv/bin/cmsAddUser "First" "Last" username

# Add a user to a contest
.venv/bin/cmsAddParticipation username -c <contest_id>

# Drop and recreate the schema (destructive)
.venv/bin/cmsDropDB && .venv/bin/cmsInitDB
```

---

## Python 3.12+ Compatibility Note

Werkzeug 0.16.x (a transitive requirement of Tornado 4.5.x) uses `ast.Str`, which was removed in Python 3.12. The file `.venv/lib/pythonX.Y/site-packages/werkzeug/routing.py` must be patched to replace `ast.Str` with `ast.Constant`.

**Affected pattern** (around the `_parts` function and `func_ast.args.defaults`):

```python
# Replace:
ast.Str(s=x)                                        → ast.Constant(value=x)
isinstance(node, ast.Str)                           → isinstance(node, ast.Constant) and isinstance(node.value, str)
node.s                                              → node.value
```

This patch has already been applied to the `.venv` in this workspace. If you recreate the virtualenv you will need to re-apply it.

---

## Credits

This project is built on top of **[preklis/cms-beu](https://github.com/preklis/cms-beu)** by **Preklis**. The contest UI refresh, browser-based editor, JavaScript language support, and the foundational admin layout improvements all originate from that project. This fork would not exist without that work — thank you.

The upstream project is **[cms-dev/cms](https://github.com/cms-dev/cms)**, the original Contest Management System used at the International Olympiad in Informatics and many national olympiads.

---

## License

This fork retains the original CMS license (GNU Affero General Public License v3). See the upstream project for the canonical license terms and contributor guidelines.
