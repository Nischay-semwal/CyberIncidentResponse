# Cyber Incident Response Simulator

A web-based cybersecurity training platform that allows learners to investigate simulated security incidents, analyse event timelines and evidence, submit findings, perform response actions, and receive rule-based scores and structured investigation reports.

The application provides a controlled environment for practising the incident-response process without interacting with real networks, devices, or production infrastructure.

## Overview

Cyber Incident Response Simulator is designed to help students understand how security analysts investigate and respond to cybersecurity incidents.

Instructors and administrators can create and publish reusable incident scenarios. Students can start an incident from a published scenario and investigate the simulated systems, security events, and evidence.

The backend validates investigation findings and response actions, records the student's decisions, calculates a score based on predefined scenario rules, and generates a structured investigation report.

## Key Features

### Authentication and Role-Based Access Control
- User registration, login, session validation, and logout.
- Separate access roles for Students, Instructors, and Administrators.
- Protected API routes and role-based permissions.
- Secure password hashing and database-backed sessions.

### Scenario Management
- Create, update, view, and publish incident scenarios.
- Restrict scenario-management operations to authorized roles.
- Separate reusable scenario templates from individual incident attempts.

### Simulated Incident Generation
- Generate independent incident instances from published scenarios.
- Create simulated affected systems, security events, and evidence.
- Present security events in a timestamp-ordered timeline.
- Include relevant events and noise events to make investigation more realistic.

### Investigation Workflow
- Start and manage an investigation based on a generated incident.
- Review incident information, affected systems, event timelines, and evidence.
- Submit structured findings, including root-cause and affected-system information.
- Perform predefined response actions.
- Validate submitted actions and their targets on the backend.
- Prevent duplicate valid actions from receiving repeated credit.

### Rule-Based Evaluation and Scoring
- Evaluate submitted findings using predefined rules and keyword-based checks.
- Validate response actions against scenario requirements.
- Calculate scores across detection, root cause, affected systems, containment, and remediation.
- Store category-wise scores, penalties, and the final score.

### Investigation Reports
- Generate a structured report after an investigation is completed.
- Include incident details, affected systems, event timeline, evidence, findings, response actions, and score.
- Persist reports in PostgreSQL.
- Support report regeneration by updating the existing report record.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js, TypeScript |
| Database | PostgreSQL |
| ORM | Prisma |
| Validation | Zod |
| Authentication | Argon2, database-backed sessions, HTTP-only cookies |
| Security | Helmet, CORS |
| Infrastructure | Docker, Docker Compose |

## Application Architecture

The application follows a client-server architecture.

1. **Frontend:** React provides the interface for authentication, scenario browsing, incident investigation, findings, actions, scores, and reports.
2. **Backend API:** Express handles requests, authentication, authorization, validation, and application logic.
3. **Business Logic:** Modular services manage scenario operations, incident generation, investigation workflows, action validation, scoring, and report generation.
4. **Database:** PostgreSQL stores users, sessions, scenarios, incidents, systems, events, evidence, investigations, actions, findings, scores, and reports.
5. **Containerization:** Docker Compose runs the frontend, backend, and database services in a local development environment.

### Investigation Workflow

```text
User Authentication
        |
        v
Browse Published Scenarios
        |
        v
Start an Incident
        |
        v
Generate Simulated Systems,
Events and Evidence
        |
        v
Investigate Timeline and Evidence
        |
        v
Submit Findings and Response Actions
        |
        v
Backend Validation
        |
        v
Complete Investigation
        |
        v
Calculate Rule-Based Score
        |
        v
Generate Investigation Report
```

## Database Design

The application uses PostgreSQL with Prisma ORM for relational data management.

The database schema covers:

- Users and Sessions
- Scenarios and Incidents
- Simulated Systems
- Security Events
- Evidence
- Investigations
- Investigation Actions
- Findings
- Scores
- Reports
- Audit and supporting records

A key design decision is the separation of **Scenario** and **Incident**:

- A Scenario acts as a reusable blueprint containing incident information, templates, required actions, and scoring rules.
- An Incident represents an individual playable instance generated from a scenario.
- Multiple incidents can be created from the same scenario, allowing independent investigation attempts.

## Getting Started

### Prerequisites

- Git
- Docker Desktop
- Docker Compose
- A modern web browser

Node.js 20+ is useful if you want to run or inspect the application outside Docker.

### 1. Clone the Repository

```bash
git clone https://github.com/Nischay-semwal/CyberIncidentResponse.git
cd CyberIncidentResponse/cyber-incident-sim
```

### 2. Configure Environment Variables

Create the backend environment file from the example:

**Windows PowerShell:**

```powershell
Copy-Item server/.env.example server/.env
```

**Linux / macOS:**

```bash
cp server/.env.example server/.env
```

Review the environment variables and change any values required for your local setup.

### 3. Start the Application

Make sure Docker Desktop is running, then execute:

```bash
docker compose up --build
```

This starts the following services:

| Service | Local URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:4000 |
| PostgreSQL | localhost:5432 |

### 4. Apply Database Migrations

In a separate terminal, run:

```bash
docker compose exec backend npx prisma migrate deploy
```

This applies the existing Prisma migrations to the PostgreSQL database.

### 5. Verify the Application

Open the backend health endpoint:

```text
http://localhost:4000/api/health
```

A successful response should indicate that the API is running and the database is connected.

Open the frontend:

```text
http://localhost:5173
```

Register an account or log in to access the application.

## API Overview

The backend exposes REST API endpoints under `/api`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate and create a session |
| GET | `/api/auth/me` | Retrieve the current user |
| POST | `/api/auth/logout` | End the current session |
| GET | `/api/scenarios` | List accessible scenarios |
| POST | `/api/scenarios` | Create a scenario |
| PATCH | `/api/scenarios/:id` | Update an unpublished scenario |
| PATCH | `/api/scenarios/:id/publish` | Publish a scenario |
| POST | `/api/incidents/scenarios/:scenarioId/start` | Generate an incident |
| GET | `/api/incidents/:incidentId` | Retrieve incident information |
| POST | `/api/incidents/:incidentId/start` | Start an investigation |
| POST | `/api/incidents/:incidentId/actions` | Submit a response action |
| POST | `/api/incidents/:incidentId/findings` | Submit an investigation finding |
| POST | `/api/incidents/:incidentId/complete` | Complete investigation and calculate score |
| POST | `/api/incidents/:incidentId/report` | Generate or refresh the report |

Access to endpoints depends on authentication, user role, and investigation ownership.

## Security and Safety

- Passwords are hashed using Argon2 before storage.
- Session tokens are generated using cryptographically secure random values.
- Only hashed session tokens are stored in the database.
- Authentication uses HTTP-only cookies.
- Protected routes enforce authentication and role permissions.
- Request payloads are validated using Zod.
- Security-related HTTP headers are configured using Helmet.
- Response actions operate on simulated records and system states.

**Important:** This is an educational simulation. It does not execute malware, conduct real phishing attacks, scan external networks, block real IP addresses, or isolate physical machines.

## Current Scope and Limitations

- The current implementation includes a credential-phishing scenario.
- Finding evaluation uses deterministic, rule-based checks and may be sensitive to wording.
- The report is stored and displayed as structured JSON; PDF export is not currently implemented.
- The project is designed for local development and educational demonstrations, not hardened public production deployment.
- Automated test coverage and security testing can be expanded.

## Future Enhancements

- Additional scenarios covering malware, suspicious logins, and data exfiltration.
- PDF export for investigation reports.
- Progressive investigation hints.
- Instructor dashboard and investigation review.
- Leaderboards and learner performance analytics.
- Improved timeline filtering and visualisation.
- Expanded automated unit, integration, and end-to-end testing.
- Production deployment and security hardening.

## Project Structure

```text
cyber-incident-sim/
│
├── client/
│   └── src/                  # React frontend
│
├── server/
│   ├── prisma/
│   │   └── schema.prisma     # Database schema
│   │
│   └── src/
│       ├── config/           # Environment and configuration
│       ├── middleware/       # Authentication and error handling
│       ├── modules/
│       │   ├── auth/         # Authentication and sessions
│       │   ├── health/       # Health check
│       │   ├── scenarios/    # Scenario management
│       │   ├── incidents/    # Incident generation
│       │   └── investigations/ # Investigation workflows
│       ├── app.ts
│       └── server.ts
│
└── docker-compose.yml
```



*Built as an educational project to demonstrate full-stack development, secure authentication, relational database design, and cybersecurity incident-response workflows.*
