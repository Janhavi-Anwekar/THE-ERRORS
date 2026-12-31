# CivicResolve | Installation guide

Extract **THE ERRORS** and open `01_Source_Code`. For a three-service demonstration follow the Nginx section and point Vite at `http://localhost`. The UI remains on port 5173.

## Local setup

These steps target **Windows PowerShell**. Open each terminal in the `01_Source_Code` folder. Use a fresh evaluation database and synthetic details. If you have a configured demonstration machine, keep its existing `.env`, database and staff accounts. Skip first-time provisioning and use [Start the application](#start-the-application).

### 1. Prerequisites

- Python 3.11 with the Windows `py` launcher, Node.js 22.12+ with npm, and a running PostgreSQL server. The prototype was developed with Python 3.11 and tested with PostgreSQL 18.
- Put PostgreSQL's `bin` directory on PATH for `createdb` and `psql`. Alternatively create the database in pgAdmin.
- A modern browser. Use localhost or HTTPS for microphone and GPS permissions. Staff activation also requires a time-based authenticator app.

### 2. Install dependencies and create a database

Run once on a clean checkout. The database command prompts for the local PostgreSQL password. Skip it if the evaluation database already exists.

```powershell
npm --prefix Frontend ci
createdb -h localhost -p 5432 -U postgres -W civicresolve_eval
Set-Location Backend
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Edit **Backend/.env** using the names in [.env.example](../01_Source_Code/Backend/.env.example). For a new local evaluation use these settings. Replace both placeholders before continuing.

```dotenv
CIVIC_API_ENVIRONMENT=development
CIVIC_API_POSTGRES_HOST=localhost
CIVIC_API_POSTGRES_PORT=5432
CIVIC_API_POSTGRES_DB=civicresolve_eval
CIVIC_API_POSTGRES_USER=postgres
CIVIC_API_POSTGRES_PASSWORD=<your local database password>
CIVIC_API_AUTH_SECRET=<a unique random secret of at least 32 characters>
CIVIC_API_ENABLE_DEV_OTP=true
CIVIC_API_DEV_OTP_LOG_PATH=.dev_otp.log
CIVIC_API_COOKIE_SECURE=false
```

For a **new installation only**, generate a random value locally with `py -3.11 -c "import secrets; print(secrets.token_urlsafe(48))"`. Keep it private and stable. Changing it can invalidate existing sessions and staff MFA enrollment. If `CIVIC_API_DATABASE_URL` is set, it takes precedence over the individual PostgreSQL settings. Check the target before migrating.

Leave AI settings blank for the manual demo. Keep local OTP logging and HTTP cookies restricted to development. Never share the environment file, OTP log, staff activation codes or authenticator secrets.

### 3. Apply migrations

In the same backend terminal run the following against the new database. Back up any existing installation before applying pending migrations.

```powershell
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m alembic current
```

The [migrations](../01_Source_Code/Database/alembic/versions/) include the department and category masters. At this revision the head is `0017_incidents`. Staff, sample complaints and remote AI indexes are separate from schema setup.

### Start the application

**Terminal 1 · API** — from the `01_Source_Code` folder.

```powershell
Set-Location Backend
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

**Terminal 2 · frontend** — from the `01_Source_Code` folder. This direct mode skips Nginx. Keep the same hostname in the browser and API URL for session cookies.

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
$env:VITE_API_BASE_URL = "http://localhost:8000"
npm --prefix Frontend run dev -- --host localhost --port 5173 --strictPort
```

Check that health reports **database = connected**. The status field alone can still say `ok` when the database is unavailable. Open [CivicResolve](http://localhost:5173) and [interactive API documentation](http://localhost:8000/api/docs). Stop each foreground server with Ctrl+C.

### Optional Nginx setup

For the three-service demo, keep Terminal 1 running. Install Nginx for Windows and make `nginx.exe` available on PATH. In another PowerShell window at the `01_Source_Code` folder, with port 80 free, run the following.

```powershell
$prefix = (Resolve-Path .\Other_Files\nginx).Path.Replace('\','/') + '/'
New-Item -ItemType Directory -Force -Path .\Other_Files\nginx\logs, .\Other_Files\nginx\temp | Out-Null
nginx.exe -p $prefix -c nginx.conf -t
if ($LASTEXITCODE -ne 0) { throw "Check the Nginx configuration" }
Start-Process nginx.exe -WorkingDirectory $prefix -ArgumentList '-c nginx.conf' -WindowStyle Hidden
Start-Sleep -Seconds 2
Invoke-RestMethod http://localhost/health
```

Restart Terminal 2's Vite process with `$env:VITE_API_BASE_URL = "http://localhost"` before running the same npm command. Open port **5173** for the UI. Port **80** proxies `/health` and `/api/` only. To stop this Nginx instance from the same window run `nginx.exe -p $prefix -c nginx.conf -s quit`.


Continue with [first administrator setup](../02_Documentation/README.md#first-administrator) and the [walkthrough](../02_Documentation/README.md#evaluator-walkthrough).
