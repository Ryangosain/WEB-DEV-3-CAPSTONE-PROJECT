# GymFit

GymFit is a gym membership and workout tracker with a React client and an Express/MongoDB API.

## Requirements

- Node.js 18+
- MongoDB (local or hosted)

## Run locally

1. Install the root and app dependencies:
   ```sh
   npm install
   npm install --prefix server
   npm install --prefix client
   ```
2. Copy `server/.env.example` to `server/.env` and set `MONGODB_URI` and a long random `JWT_SECRET`.
3. Create sample accounts and plans:
   ```sh
   npm run seed
   ```
4. Start both apps:
   ```sh
   npm run dev
   ```

The client runs at http://localhost:5173 and the API at http://localhost:5000. The Vite development server proxies `/api` requests to the API.

### Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@gymfit.local | GymFitAdmin123! |
| Trainer | trainer@gymfit.local | GymFitTrainer123! |
| Member | member@gymfit.local | GymFitMember123! |

Change these credentials before using any publicly reachable instance. New registrations always receive the `member` role; the seed command creates the demo trainer and admin.

## Features

- JWT sign-in and member registration with bcrypt password hashing and role-based API access.
- Admin membership-plan create, update, and archive; member subscriptions with start and expiry dates.
- Trainers assign routines to members; members review assigned routines and log workouts and body measurements.
- Admin expiring-membership list and revenue report grouped by plan, plus a member progress report.
- Responsive React dashboard with role-appropriate forms and data.

## API outline

- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `/api/plans` (public listing; admin writes)
- `/api/subscriptions` (member subscribes; admin lists and checks expiring memberships)
- `/api/routines` (trainer assignment and role-specific listing)
- `/api/workouts` (member workout and measurement logs)
- `/api/reports/progress/:memberId`, `/api/reports/revenue`, `/api/reports/expiring`

All dates are stored as MongoDB dates and returned as ISO-8601 JSON values. Revenue is calculated from recorded subscription prices, so later plan-price edits do not rewrite historical revenue.
