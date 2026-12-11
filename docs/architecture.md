# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Keep React Router and presentation components in `octofit-tracker/frontend/src`; use the shared `src/api/client.ts` fetch helper for every `/api` request. Each capability route will show accessible loading, success, empty, and error states, and the workout view will request suggestions for `mona@example.com` until user selection is part of the contract.
- Logic tier decision: Keep Express route handlers thin and put validation and persistence behavior in service functions in `octofit-tracker/backend/src/services/octofitService.ts`. Return model validation and missing-reference errors as deliberate 4xx responses rather than allowing casting or server errors to become 500 responses.
- Data tier decision: Define required, typed Mongoose fields and references in `octofit-tracker/backend/src/models`. Use ObjectId references for users and teams, retain seed data with stable upserts, and never clear collections that contain application-owned records.
- Activity tracking approach: Implement validated `GET /api/activities` and `POST /api/activities`. Validate `userId` and `teamId` as ObjectIds, confirm both records exist, reject missing or invalid input with 4xx responses, calculate positive points from minutes, and set `occurredAt` when creating a record.
- Team management approach: Implement validated `GET /api/teams` and `POST /api/teams`. Require a team name and mascot, default `members` to an empty array, accept existing member ObjectIds, and expose member IDs in list/create responses.
- Leaderboard approach: Aggregate `Activity.points` by `team`, resolve team names, sort descending by `totalPoints`, and add a 1-based rank to each `{ teamName, totalPoints, rank }` entry.
- Workout suggestions approach: Implement `GET /api/workouts/suggestions/:userEmail` by finding the matching user, considering the user's fitness goal and recent activity types, and selecting matching workouts. Return a deliberate 4xx for unknown email addresses and include a reason that references the user's goal or activity.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Scope: Mongoose validation and idempotent seed behavior.
  - Initial result: 4 of 5 tests fail; `User`, `Team`, `Activity`, and `Workout` required-field validation is incomplete, while seed behavior passes.
  - Pass criterion: All 5 data contract tests pass.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Scope: Activity and team contracts, leaderboard ranking, and workout suggestions.
  - Initial result: 4 of 4 tests fail; activity/team creation are unimplemented (`501`), leaderboard is empty, and workout suggestions lack a meaningful reason.
  - Pass criterion: All 4 API contract tests pass, including deliberate 4xx responses for invalid input and unknown users.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Scope: Route rendering plus loading, success, empty, error, and workout request behavior.
  - Initial result: 15 of 15 tests fail because the capability components are placeholders.
  - Pass criterion: All 15 presentation contract tests pass with accessible status and alert text.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Scope: Verify backend TypeScript compilation.
  - Initial result: Passes.
  - Pass criterion: Continue to pass after service and model implementation.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Scope: Verify frontend TypeScript compilation and Vite production build.
  - Initial result: Passes.
  - Pass criterion: Continue to pass after presentation implementation.

Implementation order:
1. Complete Mongoose schemas and rerun the data-tier tests.
2. Implement activity and team service behavior, rerun the API tests, and use failures to refine validation.
3. Implement leaderboard aggregation and workout suggestion logic, then rerun the API tests.
4. Implement presentation components and shared fetch handling from API responses, then rerun frontend tests.
5. Run backend and frontend builds last, followed by both full contract suites, to confirm tier boundaries remain intact.
