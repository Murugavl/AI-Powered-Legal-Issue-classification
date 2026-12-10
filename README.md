# Satta Vizhi — Legal Issue Classification

Satta Vizhi is a legal-document preparation application with a React frontend, a Java Spring Boot backend, and a Python AI service. The backend stores account and case data in PostgreSQL; the AI service uses Groq to process legal issue descriptions.

## Requirements

- Windows 10/11 with PowerShell (the included startup script is a PowerShell script)
- Git
- Node.js 20.19+ or 22.12+, with npm
- Java JDK 17
- Apache Maven
- Python 3.12 (recommended)
- PostgreSQL 15, or Docker Desktop with Docker Compose
- A Groq API key for the AI service

## Configure the environment

From the project root, copy the example file and edit the values:

```powershell
Copy-Item .env.example .env
```

Set `GROQ_API_KEY` to your own Groq API key and use a long, random value for `JWT_SECRET`. The database values in the example match the PostgreSQL service in `docker-compose.yml`. Keep `.env` private; it is excluded from Git.

## Run locally

### 1. Start PostgreSQL

If you have Docker Desktop installed, start only the database from the project root:

```powershell
docker compose up -d postgres
```

This exposes PostgreSQL on port `5432` and creates the `legal_document_db` database. The SQL schema is applied when PostgreSQL initializes a new data volume.

Alternatively, start a local PostgreSQL 15 instance and create a database/user matching `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` in `.env`.

### 2. Install dependencies

From the project root, create and activate a Python virtual environment, then install the NLP service dependencies:

```powershell
python -m venv nlp-python\.venv
.\nlp-python\.venv\Scripts\Activate.ps1
python -m pip install -r nlp-python\requirements.txt
```

Install the frontend dependencies:

```powershell
Set-Location frontend
npm install
Set-Location ..
```

Maven downloads the Java backend dependencies on its first run.

### 3. Start the application

With the Python virtual environment still activated, run the startup script from the project root:

```powershell
.\start_app.ps1
```

The script loads variables from the root `.env` file and opens separate PowerShell windows for the Python, Java, and frontend services. If PowerShell blocks the script, allow it for the current PowerShell process and run it again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\start_app.ps1
```

Open [http://localhost:5173](http://localhost:5173) once the services have started.

### Run services manually

If you prefer separate terminals, run each command in its own PowerShell window. In each window, first load the root `.env` values, then run that service's commands:

```powershell
# Run from the project root in each terminal
Get-Content .env | ForEach-Object {
    if ($_ -match '^\s*([^#=]+)=(.*)$') {
        [Environment]::SetEnvironmentVariable($matches[1].Trim(), $matches[2].Trim(), "Process")
    }
}

# NLP service
Set-Location nlp-python
.venv\Scripts\Activate.ps1
python main.py
```

For the other terminals, run the same `.env` loading block first, then use the corresponding commands:

```powershell
# Backend
Set-Location backend-java
mvn spring-boot:run
```

```powershell
# Frontend
Set-Location frontend
npm run dev
```

The frontend runs on port `5173`, the backend on `8080`, the NLP service on `8000`, and PostgreSQL on `5432`.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `DB_URL` | PostgreSQL JDBC URL used by the backend and NLP service |
| `DB_USERNAME`, `DB_PASSWORD` | PostgreSQL credentials |
| `JWT_SECRET` | Secret used to sign authentication tokens; set a unique, long random value |
| `GROQ_API_KEY` | Required API key for the Python AI service |
| `VITE_API_BASE_URL` | Frontend API base URL; defaults to `http://localhost:8080/api` |
| `LEGAL_PYTHON_SERVICE_URL` | Backend URL for the NLP service; defaults to `http://localhost:8000/process` |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Optional connection settings for `init_db.py` |

## Troubleshooting

- **Backend cannot connect to PostgreSQL:** Confirm PostgreSQL is running, the database exists, and the `.env` database settings match it.
- **AI requests fail:** Check that `GROQ_API_KEY` is set in the root `.env` and that the NLP service is running.
- **Frontend cannot reach the backend:** Confirm the backend is running on port `8080` and `VITE_API_BASE_URL` points to `http://localhost:8080/api`.
- **Ports are already in use:** Stop the process using `5173`, `8080`, `8000`, or `5432`, or configure the services to use different ports.
- **Login does not work on a fresh database:** Register an account in the application before logging in.
