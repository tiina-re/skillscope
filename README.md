English · [Eesti keeles](README.et.md)

# SkillScope

A competence assessment platform for creating and taking tests. Built with a Spring Boot backend, a Vue 3 frontend and a PostgreSQL database.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/dashboard-light.png">
  <img alt="Dashboard" src="docs/screenshots/dashboard.png">
</picture>

## Background

SkillScope started as a team project at the Vali-IT bootcamp ([magicflute21/testi-platvorm](https://github.com/magicflute21/testi-platvorm)).
This repository is where I continue developing the project on my own. Later changes from the team have been merged in as well.

### My contributions to the team project
- Test creation view and service (`TestService.createTest`)
- Test preview (`/tests/:testId`)
- Dashboard (`Dashboard`)
- Question bank (`QuestionService`, `GET /api/question-bank`) – editing and deleting questions
- AI chat for generating test questions, plus a review flow with ratings for AI-generated questions

### Added after the team project

**Features:**
- User management – edit, delete and reactivate users, with search
- Competence detail view (`GET /api/competences/{id}`)
- A shared filter used across all views
- Database schema diagram on the dashboard (admin only)
- Collapsible sidebar with a menu button on mobile
- Consistent styling across all views in both light and dark themes

**Tests** (JUnit 5 + Mockito + AssertJ), derived from business rules, partly written with TDD:
- services: `QuestionService`, `TestService`, `TestAttemptService`, `ResultService`, `AiQuestionService`, `AiQuestionBankService`, `UserService`
- controller: `TestController` (`@WebMvcTest` + `MockMvc`)
- plan and progress: [`docs/testing/testide-kirjutamise-plaan.md`](docs/testing/testide-kirjutamise-plaan.md) (in Estonian)

**Security fixes:**
- only ADMIN and HALDUR (manager) roles can view, edit and delete questions and tests
- the AI question chat is restricted to ADMIN and HALDUR, enforced both in the backend and in the frontend router
- the test creator's ID is taken from the session instead of the request body
- user management: only ADMIN can change roles and delete users, and an ADMIN cannot delete their own account or change their own role

## Screenshots

**AI question assistant** – describe the questions you need, and the AI drafts them with answer options

![AI generating questions](docs/screenshots/ai-generating-question.png)

**Question bank** – AI-generated questions must be reviewed by a person before they can be used

![AI question in the question bank](docs/screenshots/ai-question-in-bank.png)

**Review** – a manager rates the question, leaves feedback, and approves or rejects it

![AI question review](docs/screenshots/ai-review-question.png)

**Creating a test** – competence, level, pass mark, timer and questions

![Create a new test](docs/screenshots/new-test.png)

**Test result** – the user instantly sees their score, answered questions and time taken

![Test result](docs/screenshots/test-passed.png)

<details>
<summary><b>Taking a test</b> (3 screenshots)</summary>

**My tests** – tests assigned to the user

![My tests](docs/screenshots/my-tests.png)

**Starting a test** – description, level and timer

![Starting a test](docs/screenshots/start-test.png)

**Answering a question** – a multiple-answer question

![Answering a question](docs/screenshots/test-question-multiple.png)

</details>

## Tech stack
| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Data JPA, MapStruct, Spring AI (Gemini) |
| Frontend | Vue 3, Vite, Vue Router, Bootstrap 5 |
| Database | PostgreSQL (Docker), schema `testi_platvorm` |
| Testing | JUnit 5, Mockito, AssertJ |

## Development process
During the Vali-IT course I wrote most of the code myself. From the AI question generation feature onwards, I relied more on the AI coding assistant [Claude Code](https://claude.com/claude-code).
My role was to define the requirements and business rules, choose the approach, and review and test every change.

- **Plan before coding** – for larger changes, we compared the options first and I picked the approach
- **Tests driven by business rules** – test cases come from the rules, not from the code. I wrote the first tests
  by hand; later I specified the cases and reviewed the AI-written tests. Every test has been verified
  by deliberately breaking the code to make sure it fails
- **Project rules for the AI** – coding conventions and commands are documented in these files (in Estonian):
 - [`CLAUDE.md`](CLAUDE.md) – general overview, language and environment
 - [`backend/CLAUDE.md`](backend/CLAUDE.md) – architecture, naming conventions, access control and testing guidelines
 - [`frontend/CLAUDE.md`](frontend/CLAUDE.md) – commands, architecture and code style
 - [`docs/testing/testide-kirjutamise-plaan.md`](docs/testing/testide-kirjutamise-plaan.md)
 - [`.claude/skills/`](.claude/skills) – reusable instructions (skills) for recurring tasks, such as writing a task description or an implementation plan; some came with the course starter template

## Project structure
- backend/              Spring Boot REST API
- frontend/             Vue 3 + Vite SPA
- docs/database/        PostgreSQL schema and seed data (1_reset, 2_create, 3_import)
- docs/                 Other documentation (test plan, tasks, mockups)
- docker-compose.yml    PostgreSQL with schema and seed data

## Getting started
```bash
docker compose up -d                 # database (runs the docs/database scripts on first start)
cd backend && ./gradlew bootRun      # backend: http://localhost:8080, Swagger: /swagger-ui.html
cd frontend && npm install && npm run dev   # frontend: http://localhost:8081
cd backend && ./gradlew test         # run tests
```
