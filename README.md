# School Clinic System — Backend

The backend is the REST API for the School Clinic System. It uses Node.js,
Express, TypeScript, and MongoDB, with JWT-based authentication and
role-based access control.

## Clone the repository

```bash
git clone --branch develop --single-branch https://github.com/g13-ter/clinicBackend.git
cd clinicBackend
```

If you already cloned the complete School Clinic System, initialize its
submodules from the project root instead:

```bash
git submodule update --init --recursive
```

## Requirements

- Node.js 22 or newer and npm
- MongoDB Atlas, a local MongoDB replica set, or a standalone local MongoDB
  server

Atlas is the simplest option and supports the transactions used by the system.
For a standalone local MongoDB server, set
`MONGO_TRANSACTIONS_ENABLED=false` in `.env`. Keep transactions enabled for
Atlas or a replica set.

For an Atlas database, create a database user, allow your development IP in
Network Access, and copy the connection string from the Atlas **Connect**
dialog. Replace its username and password and include a database name such as
`/school_clinic` in the URI.

## Install and configure

Install the backend dependencies:

```bash
npm ci
```

Create a local environment file by copying the example.

PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS or Linux:

```bash
cp .env.example .env
```

Open `.env` and set at least these values:

```dotenv
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=your-generated-secret
CLIENT_ORIGIN=http://localhost:5173
PORT=5000
MONGO_TRANSACTIONS_ENABLED=true
```

Generate a suitable JWT secret with:

```bash
npm run generate-secret
```

Paste the generated value into `JWT_SECRET`. It must be at least 32 characters.
Use the MongoDB connection string for your own development database. Do not
commit `.env` or share real credentials. The remaining options and their
descriptions are in `.env.example`.

## Backend environment variables

These are the main backend variables to configure in the hosting provider's
environment settings. The values are private configuration; add the keys and
descriptions to documentation, but never commit real secrets to Git.

| Variable | Requirement | Purpose |
| --- | --- | --- |
| `BACKUP_ENCRYPTION_KEY` | Required in production; 64 hexadecimal characters | Encrypts database backups. It must represent 32 random bytes. |
| `CLIENT_ORIGIN` | Required in production | Allowed frontend origin or comma-separated origins, for example `https://clinic.example.com`. Locally, use `http://localhost:5173`. |
| `EMAIL_FROM` | Optional | Verified sender used for outgoing email, for example `School Clinic <clinic@example.com>`. |
| `JWT_SECRET` | Required; at least 32 characters | Signs authentication tokens. Generate a unique random secret for each environment. |
| `LOGIN_PROXY_SECRET` | Required in production; at least 32 characters | Shared secret for the Vercel API proxy. Configure the same value in the frontend's server-side environment. |
| `MONGO_URI` | Required | MongoDB connection string. Use a production database on a replica set. |
| `NODE_ENV` | Set to `production` in deployment | Enables production behavior, including secure session cookies. Leave unset for local development. |
| `RESEND_API_KEY` | Optional | Enables Resend email delivery. Without it, email notifications are skipped. |
| `RUN_BACKGROUND_JOBS_IN_API` | Optional; `true` or `false` | Set `true` to run scheduled jobs in the API process. Set `false` when running the separate worker with `npm run start:worker`. Do not run both copies of the jobs. |

`PORT` is usually supplied by the hosting platform; locally it defaults to
`5000`. Keep `MONGO_TRANSACTIONS_ENABLED=true` in production. For additional
settings such as email webhooks and test databases, see `.env.example`.

## Create the first administrator

There is no public sign-up. With MongoDB configured and reachable, run:

```bash
npm run seed-admin
```

For local development, the default account is `admin@clinic.com` with password
`admin123`. You can set `SEED_ADMIN_EMAIL` and `SEED_ADMIN_PASSWORD` in `.env`
before seeding to use different credentials. Change the local default after
your first login, and never use the default credentials outside local
development. The seed command does not replace an account that already exists
with the same email.

## Run the API

Start the development server:

```bash
npm run dev
```

Keep this terminal open while using the frontend. The local Vite development
server forwards `/api` requests to `http://127.0.0.1:5000` by default.

| Service | Local URL |
| --- | --- |
| API | http://localhost:5000/api |
| Health check | http://localhost:5000/api/health |
| Readiness check | http://localhost:5000/api/health/ready |
| Interactive API docs | http://localhost:5000/api-docs |

The Swagger UI is available in development mode. If you change `PORT`, update
the backend proxy target in `frontend/vite.config.ts` as well.

## Run with the frontend

In a second terminal, clone the frontend repository and follow its README:

```bash
git clone --branch nurseDashboard --single-branch https://github.com/g13-ter/clinicFrontend.git
cd clinicFrontend
npm ci
npm run dev
```

Open <http://localhost:5173>. If you cloned the complete project, use
[`frontend/README.md`](../frontend/README.md) and the root README for the
combined setup.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the API with Node's watch mode |
| `npm run build` | Compile TypeScript into `dist/` |
| `npm start` | Run the compiled API |
| `npm run seed-admin` | Create the initial administrator account |
| `npm run generate-secret` | Generate a JWT signing secret |
| `npm run typecheck` | Check backend TypeScript types |
| `npm test` | Run the backend test suite |

Tests require a separate test database configured with `MONGO_TEST_URI`; never
point it at a database containing real clinic data. See `.env.example` for the
test database requirements.

## Troubleshooting

- **The server reports missing environment variables:** check that `.env` is
  in the backend directory and that `MONGO_URI` and `JWT_SECRET` are set.
- **MongoDB connection fails:** check the connection string, network access,
  and database credentials. For Atlas, allow your current IP address.
- **MongoDB reports that transactions require a replica set:** use Atlas or a
  local replica set, or set `MONGO_TRANSACTIONS_ENABLED=false` for a standalone
  local database.
- **The browser cannot reach the API:** confirm the backend is running on port
  5000 and that `CLIENT_ORIGIN` is `http://localhost:5173`.

## Deployment configuration

Configure the production values above in the hosting provider's secret
manager. Use unique secrets instead of local development values. The frontend's
Vercel API proxy also needs `BACKEND_API_URL` ending in `/api` and the same
`LOGIN_PROXY_SECRET`. If `RUN_BACKGROUND_JOBS_IN_API=false`, run
`npm run start:worker` as a separate, always-on service.
