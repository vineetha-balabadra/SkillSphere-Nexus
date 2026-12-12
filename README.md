# SkillSphere Nexus

**Employee and Student Skill Management System using Angular, Spring Boot, and PostgreSQL**

SkillSphere Nexus is an enterprise web application designed to manage employee and student profiles, skill mappings, proficiency levels, assessments, automatic achievement certificates, learning resources, and competency frameworks in one unified platform. Existing employee, skill-catalog, assessment, framework, and external-certification workflows are seamlessly integrated with student self-service and MCQ assessment capabilities.

---

## Features

- **Employee & Student Management:** Distinct profiles, role separation (`HR_ADMIN`, `EMPLOYEE`, `STUDENT`), and self-service dashboards.
- **Skill Catalog & Mapping:** Maintain categorized skills, associate them with employees/students, and track verified proficiency.
- **MCQ Learning & Assessment Engine:** Question bank management, automated server-graded MCQ assessments, attempt limits, and submission immutability.
- **Automatic Achievement Certificates:** Automatic PDF certificate generation after passing verified assessments, with unique certificate numbers and public verification tokens.
- **Competency Frameworks & Gap Analysis:** Measure verified skill proficiency against framework targets, calculate readiness, and recommend learning resources.
- **Account Administration & Security Audit:** Account activation/deactivation controls, audit logs, and safeguards for HR administrators.
- **Robust Security:** Stateless JWT authentication, Spring Security role-based access control (RBAC), and route guards.

---

## Demo & Evaluation Login Credentials

The application provides accounts for testing role-based dashboards:

| Portal / Role | Email / Username | Password |
|---|---|---|
| HR Administrator | `admin@skillsphere.com` | `admin123456789` |
| Employee Portal | `employee@skillsphere.com` | `employee12345` |
| Student Portal | `student@skillsphere.com` | `student12345` |

**Note:** Use these credentials only if they are intended as public demo accounts. Never publish real personal or production passwords.

- **Frontend:** `http://localhost:4200`
- **Backend REST API:** `http://localhost:8080`

---

## Docker Quick Start

To run the system using Docker:

```bash
docker compose up -d
```

- Frontend: `http://localhost:4200`
- Backend health: `http://localhost:8080/actuator/health`
- PostgreSQL: Port `5433` (internal port `5432`)

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Angular 20, TypeScript, SCSS |
| Backend | Java, Spring Boot |
| Database | PostgreSQL, H2 for automated tests |
| Security | Spring Security, JWT |
| Database Migrations | Flyway |
| Document Generation | OpenPDF |
| Build Tools | Maven Wrapper, npm |

---

## Project Structure

```text
SkillSphere-Nexus/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/skillsphere/skill/
│   │   │   │   ├── controller/
│   │   │   │   ├── entity/
│   │   │   │   ├── repository/
│   │   │   │   ├── security/
│   │   │   │   └── service/
│   │   │   └── resources/
│   │   │       ├── db/migration/
│   │   │       └── application.properties
│   │   └── test/
│   ├── mvnw
│   ├── mvnw.cmd
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   └── app/
│   ├── angular.json
│   ├── package.json
│   └── package-lock.json
├── .gitignore
├── SECURITY.md
├── start-project.ps1
└── README.md
```

---

## Roles & Access Control

| Role | Access Scope |
|---|---|
| `HR_ADMIN` | Employee and student management, assessments, account administration, analytics, and certificate management. |
| `EMPLOYEE` | Employee profile, skill mapping, assessments, skill gap reports, and personal certificates. |
| `STUDENT` | Student profile, MCQ assessments, learning recommendations, and personal certificates. |

Only an HR administrator can create student accounts through `POST /api/auth/students`. The server assigns the `STUDENT` role.

---

## Key Business Logic & Calculations

### Automatic Achievement Certificates

When an authorized assessor verifies an assessment, a certificate is generated automatically if the score meets or exceeds the configured passing percentage (default: 70%).

- **Revocation:** HR administrators can revoke certificates with an audited reason.
- **Verification:** Certificates can be verified using a public verification token.
- **Download:** Learners can download their achievement certificates as PDF files.

### Skill Gap & Readiness Formula

Only verified proficiency contributes to readiness.

```text
Gap = max(0, required proficiency - current verified proficiency)

Readiness (%) =
(sum(min(current verified proficiency, required proficiency))
 / sum(required proficiency)) * 100
```

Missing and unverified skills contribute zero verified proficiency.

---

## API Highlights

### Student Management

- `POST /api/auth/students` – Create student accounts.
- `GET /api/students/me` – View student profile.
- `PUT /api/students/me` – Update student profile.
- `GET /api/students/me/skills` – View student skills.
- `POST /api/students/me/skills` – Request skills.

### Learning & Assessment

- `/api/admin/learning/` – Manage assessments, MCQ questions, and learning resources.
- `GET /api/learning/assessments` – List available assessments.
- `POST /api/learning/assessments/{id}/attempts` – Start an assessment.
- `POST /api/learning/attempts/{id}/submit` – Submit an assessment.
- `GET /api/learning/attempts` – View assessment history.

### Certificates

- `GET /api/certificates` – View certificates.
- `GET /api/certificates/{id}/download` – Download PDF certificate.
- `PUT /api/certificates/{id}/revoke` – Revoke a certificate.
- `GET /api/certificates/verify/{token}` – Verify a certificate.

### Analytics & Recommendations

- `GET /api/admin/analytics/skill-gaps?frameworkId={id}` – View skill gap analytics.
- `GET /api/learning/resources/recommendations?frameworkId={id}` – Get learning recommendations.

---

## Prerequisites

1. Java JDK compatible with the backend Maven configuration.
2. Node.js and npm.
3. PostgreSQL.
4. Git.

---

## Quick Start / Local Setup

### 1. Configure Environment Variables (PowerShell)

Set your local database and application credentials:

```powershell
$dbPassword = Read-Host "PostgreSQL password" -AsSecureString
$env:DB_PASSWORD = (New-Object System.Net.NetworkCredential('', $dbPassword)).Password

$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$jwtBytes = New-Object byte[] 48
$rng.GetBytes($jwtBytes)
$env:JWT_SECRET = [Convert]::ToBase64String($jwtBytes)
$rng.Dispose()

$env:INITIAL_ADMIN_USERNAME = Read-Host "Initial HR admin email"
$adminPassword = Read-Host "Initial HR admin password (12+ characters)" -AsSecureString
$env:INITIAL_ADMIN_PASSWORD = (New-Object System.Net.NetworkCredential('', $adminPassword)).Password
```

### 2. Optional Environment Configuration

| Variable | Default | Purpose |
|---|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/skillsphere_db` | PostgreSQL JDBC URL |
| `DB_USERNAME` | `postgres` | PostgreSQL username |
| `CERTIFICATE_ISSUER` | `SkillSphere Nexus` | Certificate issuer |
| `CERTIFICATE_PASSING_PERCENTAGE` | `70` | Passing percentage |
| `CERTIFICATE_FONT_PATH` | Platform auto-discovery | Unicode font path |

### 3. Launch the Applications

You can start both applications using the included PowerShell script:

```powershell
.\start-project.ps1
```

Or start them manually in separate terminals.

**Backend:**

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Backend runs at `http://localhost:8080`.

**Frontend:**

```powershell
cd frontend
npm ci
npm start
```

Frontend runs at `http://localhost:4200`.

---

## Testing & Quality Assurance

Run backend tests:

```powershell
cd backend
.\mvnw.cmd test
```

Build the frontend:

```powershell
cd frontend
npm run build
```

---

## Troubleshooting

- **PostgreSQL Connection Failure:** Verify PostgreSQL is running and the `skillsphere_db` database exists.
- **Port Conflicts:** Ensure ports `8080` and `4200` are available.
- **Login Issues:** Verify `JWT_SECRET` and the initial administrator credentials are configured correctly.
- **Frontend Dependency Issues:** Run `npm ci` inside the frontend folder.

---

## Project Repository

- **Team Project:** https://github.com/ranga0011/skillsphere-nexus
- **Individual Repository:** https://github.com/vineetha-balabadra/SkillSphere-Nexus

---

## Conclusion

SkillSphere Nexus provides an integrated platform for employee and student skill management, learning, assessments, career development, competency analysis, and achievement certification. It combines Angular, Spring Boot, and PostgreSQL to deliver a unified enterprise learning and career guidance system.
