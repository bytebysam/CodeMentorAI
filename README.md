# CodeMentorAI

An AI-assisted coding learning platform that helps beginner programmers understand mistakes, learn the concepts behind them, and improve through guided feedback instead of simply copying complete solutions.

CodeMentorAI combines a React-based coding workspace with a Java Spring Boot backend, a MySQL problem library, and Google Gemini for code analysis and progressive hints.

## Overview

The learning flow is designed around guided problem-solving:

1. Choose a coding problem.
2. Write and submit Java code in the editor.
3. Request AI-powered analysis and review the feedback.
4. Ask for progressive hints when stuck.
5. Use the explanations to revise the code and learn from mistakes.

The central idea is simple: **help learners understand how to reach an answer, not just show them one.**

## Features

- **Code workspace:** Write code in an embedded Monaco Editor.
- **AI code analysis:** Submit code for Gemini-powered feedback, including issue identification and explanations.
- **Progressive hints:** Request increasingly specific guidance without immediately revealing a complete solution.
- **Problem library:** Retrieve coding problems and their details from a MySQL database through REST endpoints.
- **Learning-focused feedback:** Receive contextual guidance based on the selected problem and submitted code.

> The project currently provides the core problem, analysis, and hint workflows. Features such as persistent learner profiles, detailed progress tracking, secure code execution, and automated test-case evaluation are not presented as completed functionality.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JavaScript, Vite |
| Code editor | Monaco Editor |
| HTTP communication | Axios |
| Backend | Java, Spring Boot |
| Data access | Spring Data JPA, Hibernate |
| Database | MySQL |
| AI integration | Google Gemini API, Google GenAI Java SDK |
| API style | REST |
| Version control | Git, GitHub |

## Architecture

```text
┌─────────────────────────────────┐
│          React Frontend         │
│                                 │
│  Problem Library                │
│  Monaco Code Editor             │
│  Analysis and Hint Interface    │
└────────────────┬────────────────┘
                 │ HTTP / REST
                 ▼
┌─────────────────────────────────┐
│       Spring Boot Backend       │
│                                 │
│  Problem and Mentor Controllers │
│  Problem Repository             │
│  Gemini Service                 │
└───────────┬─────────────┬───────┘
            │             │
            ▼             ▼
       ┌─────────┐  ┌──────────────┐
       │  MySQL  │  │ Google Gemini│
       └─────────┘  └──────────────┘
```

## Repository Structure

```text
CodeMentorAI/
├── backend/
│   ├── src/main/java/
│   ├── src/main/resources/
│   ├── pom.xml
│   └── README.md
├── frontend/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Java JDK 25
- Node.js and npm
- MySQL
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/bytebysam/CodeMentorAI.git
cd CodeMentorAI
```

### 2. Configure the database

Create the database in MySQL:

```sql
CREATE DATABASE codementorai;
```

Configure the database username and password using environment variables. The backend's `application.properties` reads the password from `DB_PASSWORD`.

**Windows PowerShell:**

```powershell
$env:DB_PASSWORD="your_mysql_password"
$env:GEMINI_API_KEY="your_gemini_api_key"
```

Set these variables in the same terminal session from which you start the backend. Do not commit real credentials or API keys.

### 3. Run the backend

Open a terminal in the `backend` directory:

```powershell
.\mvnw.cmd spring-boot:run
```

The backend starts at:

```text
http://localhost:8080
```

Health endpoint:

```text
GET http://localhost:8080/api/health
```

### 4. Run the frontend

Open a second terminal in the `frontend` directory:

```bash
npm install
npm run dev
```

Use the local development URL printed by Vite. The frontend is configured to communicate with the backend API at `http://localhost:8080/api`.

## Backend API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check backend status |
| GET | `/api/problems` | Retrieve coding problems |
| POST | `/api/mentor/analyze` | Request AI code analysis |
| POST | `/api/mentor/hint` | Request a progressive hint |

## Configuration and Security

- Keep `GEMINI_API_KEY` on the backend; never expose it in frontend code.
- Supply the MySQL password through `DB_PASSWORD`, not as a literal value in source control.
- Keep local environment files and credentials out of Git.
- The database must be available before starting the backend.

## Development Notes

CodeMentorAI was built as an individual project and presented in a hackathon context under the team name **Nightbuild**.

The project explores how an AI model can be integrated into a structured learning workflow: problem selection, code submission, contextual analysis, and incremental hints.

## Future Improvements

Potential next steps include:

- Support for additional programming languages
- Learner accounts and persistent progress
- Concept-level performance tracking
- Adaptive problem recommendations
- Automated test-case evaluation
- Secure sandboxed code execution

---

**CodeMentorAI — Learn to solve, not just to copy.**
