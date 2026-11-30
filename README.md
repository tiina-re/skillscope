🇬🇧 English · [🇪🇪 Eesti keeles](README.et.md)

# SkillScope

A platform for creating and taking tests to assess competences: Spring Boot backend + Vue 3 frontend + PostgreSQL database.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/dashboard-light.png">
  <img alt="Dashboard" src="docs/screenshots/dashboard.png">
</picture>

## Background

The project started as a team project during the Vali-IT course ([magicflute21/testi-platvorm](https://github.com/magicflute21/testi-platvorm)).
This repo is my personal continuation where I keep developing the project. Later changes from the team have also been brought over here.

### My contribution to the team project
- Test creation view and service (`TestService.createTest`)
- Test preview (`/tests/:testId`)
- Dashboard (`Dashboard`)
- Question bank (`QuestionService`, `GET /api/question-bank`) – editing and deleting questions
- AI chat for generating test questions and review of AI questions with a rating

### Added after the team project

**Features:**
- User management – editing, deleting and reactivating + search
- Competence view content (`GET /api/competences/{id}`)
- Unified filter across all views
- Database schema on the dashboard (admin view)
- Sidebar opens from a menu button in mobile view
- View styles unified in light and dark theme

**Tests** (JUnit 5 + Mockito + AssertJ), written based on business rules, partly with TDD:
- services: `QuestionService`, `TestService`, `TestAttemptService`, `ResultService`, `AiQuestionService`, `AiQuestionBankService`, `UserService`
- controller: `TestController` (`@WebMvcTest` + `MockMvc`)
- plan and status: [`docs/testing/testide-kirjutamise-plaan.md`](docs/testing/testide-kirjutamise-plaan.md) (in Estonian)

**Security fixes**:
- only ADMIN and HALDUR (manager) can view, edit and delete questions and tests
- the AI question chat is available only to ADMIN and HALDUR (both in the backend and in the frontend router)
- the test creator's ID is taken from the session, not from the request
- user management: only ADMIN can change roles and delete users, ADMIN cannot delete themselves or change their own role

## Preview

**AI question assistant** – you describe the questions you want, the AI creates them together with answer options

![AI generating questions](docs/screenshots/ai-generating-question.png)

**Question bank** – AI questions wait for human review before they can be used

![AI question in the question bank](docs/screenshots/ai-question-in-bank.png)

**Review** – a manager rates the question, gives feedback and approves or rejects it

![AI question review](docs/screenshots/ai-review-question.png)

**Creating a test** – competence, level, pass percentage, timer and questions

![Create a new test](docs/screenshots/new-test.png)

**Test result** – the user immediately sees the points, answered questions and time spent

![Test result](docs/screenshots/test-passed.png)

<details>
<summary><b>Taking a test</b> (3 images)</summary>

**My tests** – tests assigned to the user

![My tests](docs/screenshots/my-tests.png)

**Starting a test** – description, level and timer

![Starting a test](docs/screenshots/start-test.png)

**Answering a question** – a question with multiple correct answers

![Answering a question](docs/screenshots/test-question-multiple.png)

</details>

## Technologies
| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Data JPA, MapStruct, Spring AI (Gemini) |
| Frontend | Vue 3, Vite, Vue Router, Bootstrap 5 |
| Database | PostgreSQL (Docker), schema `testi_platvorm` |
| Tests | JUnit 5, Mockito, AssertJ |

## Development process
During the initial Vali-IT study period I developed the project mostly by writing the code myself; when adding the AI question generation feature and afterwards, I used the AI assistant [Claude Code](https://claude.com/claude-code) more.
My role was defining the requirements and business rules, choosing the solutions, and reviewing and testing every change.

- **Plan before code** – for larger changes we analysed the options first and I chose the suitable one
- **Tests based on business rules** – test cases come from the rules, not from the code; I wrote the first tests
  by hand, later I wrote down the cases and reviewed the tests written by the AI. Every test has been verified
  by breaking the code (the test must turn red)
- **Project rules for the AI** – code conventions and commands are written down in these files (in Estonian):
 - [`CLAUDE.md`](CLAUDE.md) – general overview, language and environment
 - [`backend/CLAUDE.md`](backend/CLAUDE.md) – architecture, naming rules, access control and rules for writing tests
 - [`frontend/CLAUDE.md`](frontend/CLAUDE.md) – commands, architecture and code style
 - [`docs/testing/testide-kirjutamise-plaan.md`](docs/testing/testide-kirjutamise-plaan.md)
 - [`.claude/skills/`](.claude/skills) – instructions for recurring tasks (skills), e.g. creating a task and an implementation plan; some came with the course template

## Structure
- backend/              Spring Boot REST API
- frontend/             Vue 3 + Vite SPA
- docs/database/        PostgreSQL schema and seed data (1_reset, 2_create, 3_import)
- docs/                 Other documentation (test plan, tasks, mockups)
- docker-compose.yml    PostgreSQL with schema and seed data

## Running
```bash
docker compose up -d                 # database (on first run executes the docs/database scripts)
cd backend && ./gradlew bootRun      # backend: http://localhost:8080, Swagger: /swagger-ui.html
cd frontend && npm install && npm run dev   # frontend: http://localhost:8081
cd backend && ./gradlew test         # tests
```
