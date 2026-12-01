# ExamSphere

ExamSphere is a web application for practicing multiple-choice exams. Students select an exam, take timed practice tests, and review their results. Admins manage the test catalog and review student performance.

## Features

- **Exam catalog** with practice sets for SAT, GRE, IELTS Academic Reading, CAT, and UPSC. Tests tagged for the student's selected exam appear first, followed by other available tests.
- **Timed exams** with a server-managed deadline and saved answers. Refreshing restores the session, and the server submits expired sessions even if the student closes the page.
- **Results and answer review** with scores, selected answers, correct answers, and explanations where available. New attempts preserve the question wording and answer key from the start of the exam.
- **Exam-specific leaderboards** based on total points from completed tests tagged for the student's exam.
- **Admin dashboard** for subjects, tests, questions, exam tags, attempt history, and result analytics.
- **Account settings** with profile editing, password changes, and email-based password recovery when configured.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router, Axios |
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA |
| Database | PostgreSQL |
| Authentication | JWT and BCrypt |
| Password reset email | Resend |

## Run locally on Windows

Install **JDK 21**, **Node.js 22.12 or later**, and **PostgreSQL**. Start PostgreSQL and create an empty database named `examsphere` in pgAdmin or with `psql`.

Clone the repository if you do not already have a copy.

```powershell
git clone https://github.com/Sujoy1125/examsphere.git
Set-Location .\examsphere
```

### 1. Start the backend

From the repository root, open a PowerShell terminal and run:

```powershell
Set-Location .\backend\examsphere-backend

$env:DATABASE_URL = 'jdbc:postgresql://localhost:5432/examsphere'
$env:DATABASE_USERNAME = 'postgres'
$dbPassword = Read-Host 'PostgreSQL password' -AsSecureString
$env:SPRING_DATASOURCE_PASSWORD = [System.Net.NetworkCredential]::new('', $dbPassword).Password
$env:JWT_SECRET = [guid]::NewGuid().ToString('N') + [guid]::NewGuid().ToString('N')

.\mvnw.cmd spring-boot:run
```

Use your own PostgreSQL role if it differs from `postgres`. The Maven wrapper installs the project's Maven version on first use. Once the backend starts, check [http://localhost:8080/health](http://localhost:8080/health).

Hibernate creates or updates the tables. The startup SQL loads the exam-tagged practice sets and the older practice tests once per database. The generated JWT secret is for local use. Generating a new secret invalidates sign-ins issued with the previous one.

### 2. Start the frontend

From the repository root, open a second PowerShell terminal and run:

```powershell
Set-Location .\frontend

$env:VITE_API_URL = 'http://localhost:8080/api'
npm.cmd ci
npm.cmd run dev
```

Open [http://localhost:5173](http://localhost:5173). Run `npm.cmd ci` on the first setup or after a dependency change. Stop Vite before reinstalling dependencies on Windows.

### 3. Set up a local admin account

Register a dedicated account through the app. On your **local development database**, run this statement in pgAdmin's Query Tool, replacing the address with the one you registered:

```sql
UPDATE users
SET role = 'ADMIN'
WHERE email = 'your-admin-email@example.com';
```

Sign in again with that account at [http://localhost:5173/admin-login](http://localhost:5173/admin-login) using the password you chose during registration.

## Configuration

Set environment variables on the process that uses them.

| Variable | Where | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Backend | PostgreSQL JDBC URL, such as `jdbc:postgresql://localhost:5432/examsphere` |
| `DATABASE_USERNAME` | Backend | PostgreSQL role name |
| `SPRING_DATASOURCE_PASSWORD` | Backend | PostgreSQL role password |
| `PORT` | Backend | HTTP port, defaults to `8080` |
| `JWT_SECRET` | Backend | Signing secret. Use a persistent, randomly generated secret in deployed environments |
| `VITE_API_URL` | Frontend | API base URL including `/api`. Set it before building the frontend |
| `RESEND_API_KEY` | Backend | API key for password reset email |
| `PASSWORD_RESET_FROM` | Backend | Sender address on a verified sending domain |
| `PASSWORD_RESET_FRONTEND_URL` | Backend | Public frontend origin used to build the reset link |

Password reset requires all three email settings. Reset links are single-use and expire after 30 minutes. Store database credentials, JWT secrets, and email API keys in environment variables or your hosting provider's secret settings.

## Build

From `frontend/`:

```powershell
npm.cmd run build
npm.cmd run preview
```

From `backend/examsphere-backend/`, with the backend database environment variables set:

```powershell
.\mvnw.cmd package
```

The frontend output is written to `frontend/dist/`. The backend JAR is written to `backend/examsphere-backend/target/`.

## Deployment

The repository includes a [Dockerfile](Dockerfile) and a [Render configuration](render.yaml). See the [deployment guide](DEPLOYMENT_GUIDE.md) for the service layout and password reset settings. Use a JDBC-compatible database URL for Spring Boot, set `VITE_API_URL` to the deployed API before building, and configure the frontend host to serve `index.html` for routes such as `/results` and `/reset-password`.

## Project layout

```text
frontend/                       React application
backend/examsphere-backend/     Spring Boot API and SQL seed scripts
Dockerfile                      Backend container build
render.yaml                     Render service configuration
DEPLOYMENT_GUIDE.md             Deployment details
```

