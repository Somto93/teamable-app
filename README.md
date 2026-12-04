# Teamable — Full-Stack Application & Cloud Deployment Lab

**Vue 3 · Node.js · Express · MongoDB · Jest · Supertest · Linux · DigitalOcean · npm**

> A hands-on learning project built as part of **TechWorld with Nana's IT Fundamentals course**. Teamable is a profile-management demo application that helped me connect frontend development, backend APIs, databases, automated testing, application packaging and deployment on a Linux cloud server.

**Repository:** [Somto93/teamable-app](https://github.com/Somto93/teamable-app)  
**Project type:** Guided course project with hands-on implementation and troubleshooting  
**Status:** Learning/demo application — not presented as a production-grade service

## What the application does

Teamable displays a sample user's **name, email and interests** and lets the user edit and submit updates. The Vue frontend communicates with an Express API, which reads and writes a record in MongoDB.

- View a profile through `GET /get-profile`.
- Edit fields in the Vue interface and submit them through `POST /update-profile`.
- Persist profile updates in the MongoDB `company_db.employees` collection.
- Validate basic input and exercise application logic using Jest and Supertest.

## Architecture

```text
Browser
  |
  v
Vue 3 frontend (compiled into dist/)
  |
  | HTTP requests: GET /get-profile, POST /update-profile
  v
Node.js / Express API (port 3000)
  |
  | MongoDB Node.js driver
  v
MongoDB (company_db.employees, local server connection)

Deployment lab: Linux virtual machine hosted on DigitalOcean
```

Express also serves the built frontend from the `dist/` directory. The application and database were deployed as part of a cloud-server learning exercise; this diagram describes the application components, not a high-availability or multi-server production architecture.

## Tools and technologies

| Layer | Technology | What I practised |
| --- | --- | --- |
| Frontend | HTML, CSS, JavaScript, Vue 3 | Components, bindings, events, user input, API calls |
| Backend | Node.js, Express 5 | REST-style endpoints, JSON request handling, static file serving |
| Persistence | MongoDB, MongoDB Node.js driver | Connection configuration, CRUD-style operations, upsert |
| Testing | Jest, Supertest | Unit tests for validators and HTTP endpoint tests |
| Build and packaging | Vue CLI, npm | `npm run build`, `npm pack`, dependency classification |
| Infrastructure | Ubuntu Linux, DigitalOcean | VM provisioning, SSH/SCP, server-side runtime troubleshooting |
| Security learning | Linux/network access controls, MongoDB authentication | Restricting database access and separating credentials from source code |

## Repository structure

The inspected `teamable-1.0.1.tgz` package contains these key files:

```text
teamable-app/
├── src/
│   ├── App.vue
│   ├── main.js
│   └── profile.jpeg
├── server.js
├── validator.js
├── tests/
│   ├── server.test.js
│   └── validator.test.js
├── package.json
└── dist/                 # generated frontend build (present in the packaged artifact)
```

The exact source repository structure may also include `index.html`, `package-lock.json`, and project configuration files. The packaged artifact is a distribution snapshot and may not contain every development file.

## API endpoints

### `GET /get-profile`

Retrieves the profile identified by `id: 1` from MongoDB and returns its `name`, `email` and `interests` fields. If the record is not found, the current implementation returns an empty object.

**Example response**

```json
{
  "name": "Anna Smith",
  "email": "anna.smith@example.com",
  "interests": "coding"
}
```

### `POST /update-profile`

Accepts JSON fields representing the user profile and writes them to MongoDB with `updateOne(..., { upsert: true })`.

**Example request**

```json
{
  "name": "Anna Smith",
  "email": "anna.smith@example.com",
  "interests": "cloud engineering"
}
```

**Example success response**

```json
{ "info": "user profile data updated successfully" }
```

This is a learning API; it does **not** implement account login, per-user permissions or production-ready input validation.

## Run locally

**Prerequisites:** Node.js compatible with the installed dependencies, npm, and a reachable MongoDB instance. I encountered a Node.js 18 compatibility error with newer dependencies during cloud deployment and investigated upgrading the server runtime to Node.js 24.

```bash
# From the project root
npm install
npm run build
npm test
npm start
```

The Express server listens on `http://localhost:3000`. It serves the compiled Vue frontend from `dist/`. For Vue-only development, `npm run serve` starts the Vue CLI development server on the port displayed by Vue CLI.

**Database configuration:** The current sample `server.js` expects a MongoDB instance at `127.0.0.1:27017`, uses database `company_db`, collection `employees`, and reads `DB_USER` and `DB_PASS` environment variables for the authenticated connection. Do not hardcode credentials or commit real `.env` files. Set up the database user and access restrictions before using the authenticated path.

> **Implementation note:** The `DEV` connection-string branch in the inspected v1.0.1 artifact contains an extra space after `mongodb://`. Correct that in the source before relying on it for unauthenticated local development. Review and test runtime configuration before deploying.

## Test coverage included in the package

- **Jest unit tests:** basic valid/invalid email checks and empty/non-empty payload checks.
- **Supertest endpoint tests:** valid and empty requests to `POST /update-profile`.

Run with:

```bash
npm test
```

The tests are present in the artifact; this README does not claim they all pass in every environment. The successful-update test needs a working MongoDB connection. The current validator is intentionally basic (for example, it checks for `@` rather than full email syntax), and the server's connection lifecycle and error handling need improvement before production use.

## Packaging and deployment workflow

1. Build the Vue frontend using `npm run build`, producing `dist/`.
2. Package the runnable application with `npm pack`, producing an archive such as `teamable-1.0.1.tgz`.
3. Transfer the archive from the **local machine** to the DigitalOcean Linux server using `scp` over SSH.
4. Extract the archive on the server, install runtime dependencies and configure MongoDB access.
5. Start the Express service with `npm start` and verify profile retrieval and update flows.

```bash
# Local workstation (example)
scp teamable-1.0.1.tgz USER@SERVER:/home/USER/

# On the server (example, adjust paths and user)
mkdir -p teamable-release
cd teamable-release
tar -xzf ../teamable-1.0.1.tgz
cd package
npm install --omit=dev
npm start
```

> `npm pack` packages a build artifact; it does not itself provision infrastructure, configure a service manager or establish HTTPS. For repeatable unattended deployment, add a `systemd` service or process manager and a reverse proxy as future improvements.

## Security and operational lessons

During the lab, I practised SSH-based access, Linux server configuration and securing the database rather than treating public cloud deployment as a simple file upload. Key areas to validate for any deployment include:

- MongoDB authentication and least-privilege database users.
- Binding database services to appropriate interfaces and limiting port `27017` exposure.
- Cloud firewall and host firewall rules, particularly for SSH and application traffic.
- Keeping secrets in environment variables or a suitable secret manager, never in Git.
- Running application services with a non-root account where practical.
- Matching Node.js runtime versions to npm dependency requirements.

**Honest scope:** This repository does not establish that all of these are implemented as production-grade controls. It documents a training deployment and areas explored or identified for hardening.

## Troubleshooting I encountered

**404 on `localhost:3000/`:** Express serves `dist/`; until I built the Vue application, there was no generated frontend page for Express to serve. Resolved by adding the build script and running `npm run build`.

**Node.js compatibility:** On the Ubuntu cloud VM, the existing Node.js v18.19.1 runtime encountered an `ArrayBuffer.prototype.resizable` error inside a transitive dependency (`webidl-conversions`). I investigated the installed package source and NodeSource upgrade path to Node.js 24. This illustrated why runtime versions should be verified before deploying packages built with newer dependencies.

**SCP file path:** Initially attempted to use a local Windows/WSL path while logged in to the remote server. Learned that `scp` should be executed on the machine that can access the source archive, using `user@host:/destination` for the target.

## Key takeaways

- Understood how the browser, Node.js API and database cooperate to fulfil a simple user flow.
- Developed and built Vue components and connected them to Express endpoints.
- Used MongoDB persistence instead of relying solely on hardcoded responses.
- Practised unit and API testing with Jest and Supertest.
- Learned the difference between application source, compiled frontend and distribution package.
- Practised Linux cloud deployment, SSH/SCP, package/runtime management and troubleshooting.

## Next improvements

- Refactor to connect to MongoDB once and handle errors reliably, rather than repeatedly connecting and closing in handlers.
- Strengthen request validation, return appropriate HTTP status codes, and add authentication/authorisation.
- Add test database isolation and reliable integration-test setup/teardown.
- Remove nested archives and unnecessary generated files from future packages.
- Add a `systemd` service and reverse proxy with HTTPS; verify configuration before making the app publicly accessible.
- Add CI checks to build and test changes before packaging.

## Course acknowledgement

Built as part of **TechWorld with Nana — IT Fundamentals**, following the guided Teamable application exercises and extending my understanding through hands-on setup, deployment and troubleshooting. Credit for the original learning project and curriculum belongs to the course creators. This repository represents my learning implementation; it should not be mistaken for an independently designed commercial product.
