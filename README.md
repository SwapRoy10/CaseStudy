# CaseStudy

Find study partners in your course, matched on grade goal, work style and shared free time. Built for CSDS 393 at Case Western Reserve University.

## Live demo

**https://casestudy393.netlify.app**

No account needed: on the sign in page, under **Demo**, pick a course and a student and click **Sign in as this student**. You can also sign in with a sample email; every sample account uses the password `casestudy123`.

| Student | Email | Course |
| --- | --- | --- |
| Maya Chen | `mxc1001@case.edu` | CSDS 393 (36 students, the main demo class) |
| Alex Rivera | `axr101@case.edu` | SAMPLE 101 (the testing doc's sample class) |

Candidate cards show no names or contact details until a match is accepted (PR-1). Names appear in the Group tab after a request is accepted.

The backend is on a free Render instance that sleeps after about 15 minutes without traffic, so the first load can take up to a minute.

### How it's deployed

| Part | Host | Notes |
| --- | --- | --- |
| Frontend | Netlify | Builds `frontend/`. [`frontend/public/_redirects`](frontend/public/_redirects) forwards `/api/*` to the backend, so the browser only talks to one site and the `SameSite=Strict` session cookie works |
| Backend | Render | Builds `backend/` with `npm ci --include=dev && npm run build`, starts with `npm start`. Health check: `/api/health` |
| Database | Supabase (Postgres) | The backend connects through Supabase's pooler. Migrations and the seed are run by hand from a laptop (see [database/README.md](database/README.md)) |

The backend's production settings live in Render's environment variables, never in the repo: `NODE_ENV=production`, `DATABASE_URL`, `DIRECT_URL`, `SESSION_SECRET`, `CORS_ORIGIN` and `TRUST_PROXY=2` (Netlify's proxy plus Render's load balancer). Every setting is described in [backend/.env.example](backend/.env.example). The demo student picker is off by default in production; the hosted demo turns it on with `DEMO_ROUTES=true` because all of its data is sample data.

## Run it locally

Needs Node 22+.

```bash
npm run setup     # installs root, backend and frontend dependencies
cd backend
npx prisma generate
cd ..
npm run dev       # backend on :4000 + frontend on :5173, both auto-reload
```

Open http://localhost:5173. The green "API connected" dot means the frontend is reaching the backend. Use the **Demo** picker on the sign in screen to switch students with one click, or sign in with a sample account above.

With no `DATABASE_URL` set, the backend runs on built-in sample data in memory. To use Postgres instead, see [database/README.md](database/README.md).

### Running the demo build

```bash
npm run demo        # builds both, serves the production build on :4173
npm run smoke:demo  # in a second terminal: checks frontend ↔ backend end to end
```

Full walkthrough: [docs/demo/checklist.md](docs/demo/checklist.md).

## Testing

| What | How | Details |
| --- | --- | --- |
| Functional tests | `npm test` | Test cases from the functional testing doc, each mapped to an SRS requirement. The matching cases are in [`backend/src/matching/functional.test.ts`](backend/src/matching/functional.test.ts), and sections 5.1–5.4 and 5.7 are in [`backend/src/functionalDoc.test.ts`](backend/src/functionalDoc.test.ts) |
| Database tests | `npm run db:up`, then `npm test` | Need a local Postgres (Docker). They skip themselves on any database that isn't local, so they can never change shared data |
| Coverage | `npm run coverage` | V8 coverage with minimum thresholds (90% lines, statements and functions, 80% branches). Results and what they mean: [docs/coverage.md](docs/coverage.md) |
| Mutation testing | `cd backend && npm run test:mutation` | Stryker on the matching code. See [docs/coverage.md](docs/coverage.md#mutation-testing) |
| Integration | `npm run smoke` | End-to-end check against running dev servers |

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs on every push and pull request: backend typecheck, every test against its own Postgres, coverage (the HTML report is saved as the `backend-coverage` artifact), frontend tests and build, and the smoke test against the production build.

### Bug tracking

Bugs and doc/code mismatches are tracked as [GitHub Issues](https://github.com/SwapRoy10/CaseStudy/issues). Each one names the test that found it, the steps, the expected and actual result, and the owner from the testing doc's section 6.2. Fixes go through a pull request whose commit says `Fixes #N`, so the issue closes when CI passes and the PR is merged.

## Scripts (run from the repo root)

| Script | What it does |
| --- | --- |
| `npm run setup` | Install everything |
| `npm run dev` | Run backend + frontend in dev mode |
| `npm run demo` | Build and run the production version |
| `npm test` | Backend tests |
| `npm run coverage` | Backend tests with a coverage report |
| `npm run typecheck` | Typecheck backend and frontend |
| `npm run smoke` | Integration check against running dev servers |
| `npm run db:up` / `db:down` | Start or stop the local Postgres container and apply migrations |
| `npm run db:seed` | Load the sample courses, students, profiles and reviews |

## Layout

```
CaseStudy/
├── frontend/              React + Vite
│   ├── public/_redirects  Netlify: forwards /api to the backend
│   └── src/
│       ├── components/    Reusable UI
│       ├── pages/         One file per screen (sign in, matches, requests, group, profile, account)
│       ├── services/      api.ts: every backend call goes through here
│       └── types/         Mirrors backend types
├── backend/               Express + TypeScript
│   ├── prisma/            Schema, migrations and the seed script
│   └── src/
│       ├── routes/        URL → controller
│       ├── controllers/   Validate input, call a module, send the response
│       ├── middleware/    Session, rate limits, logging, error → HTTP mapping
│       ├── auth/          Sign in, passwords and session cookies
│       ├── matching/      Matching algorithm and its tests
│       ├── profile/       Course profiles and availability
│       ├── courses/       Course list for the current term
│       ├── enrollment/    Roster import
│       ├── requests/      Match requests and groups
│       ├── reviews/       Peer reviews
│       ├── memory/        In-memory versions of the above, used with no database
│       ├── app.ts         Builds the Express app
│       └── server.ts      Starts it
├── database/              Local Postgres setup and a sample Canvas roster
├── docs/                  Matching notes, API reference, coverage, demo checklist
├── scripts/smoke.mjs      End-to-end check used by `npm run smoke` and CI
└── .github/workflows/     CI: tests, coverage, builds, and a full demo smoke test
```

Feature modules sit directly under `backend/src/` and keep their tests next to the code. Modules throw typed errors (for example `StateConflictError`), and `middleware/errorHandler.ts` turns them into HTTP responses with one error format (SDD 10.3), so modules never deal with Express.

## Original code and AI use

Every source file starts with a one-line label saying who wrote it:

- `original code by <name>`: written by that team member by hand (Swap, Somesh, Marana or Alkim)
- `collaborative code by the group and claude ...`: written by the team with help from Claude
- `test code generated with claude from the functional testing plan`: tests generated from our functional testing doc, then reviewed and edited by the team

[Prompts.txt](Prompts.txt) summarizes the prompts used for the AI-assisted code and lists the later changes made to those files by hand.

## Known bugs and omissions

Open bugs are tracked in [GitHub Issues](https://github.com/SwapRoy10/CaseStudy/issues). The full list of resolved bugs, outstanding bugs and deferred features is in our *Known Bugs and Omissions* document.

## More docs

- [docs/api/README.md](docs/api/README.md): every API route, with requests and responses
- [docs/README.md](docs/README.md): how the matching algorithm works
- [docs/coverage.md](docs/coverage.md): coverage and mutation testing results
- [database/README.md](database/README.md): local Postgres, migrations and seeding