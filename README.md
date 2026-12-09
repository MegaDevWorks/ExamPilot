# ExamPilot frontend

A responsive React + Vite + Tailwind frontend for an SSC preparation product.

## Run locally
1. Install Node.js 20+.
2. In this directory run `npm install`.
3. Copy `.env.example` to `.env` and configure `VITE_API_BASE_URL` if a backend exists.
4. Run `npm run dev` and open the local URL printed by Vite.
5. Create a production build with `npm run build`.

## Included
- Public pages: `/`, `/features`, `/pricing`, `/exams/ssc`, `/login`, `/register`, `/privacy`, `/terms`
- Student pages under `/app/*`
- Separate admin pages under `/admin/*`
- Real question data adapter and question player based on `public/data/questions.jsonl`
- JSONL/JSON question importer with validation preview and duplicate detection
- Responsive navigation, local demo interactions, bookmarks, answer feedback, task completion, search, filtering, pagination and toast messages.

## Question dataset inspection
The supplied file contains **153 JSONL records** (one JSON object per line), all `SSC-CGL`, `GK`, `pre` tier and `mcq`. Years: 2019–2025. All records have four options. Records group into 125 distinct paper identifiers/titles. Chapter coverage is 142 Ancient Indian History and 11 Agriculture. `solution` is populated in all 153 records; there is no dedicated Hindi question/explanation field in the supplied records. `decision` is absent/null on 135 records; `solution_images` is null on 22. `held_on` is populated, though some values are date strings and some are human-readable dates. The app preserves the source fields and normalizes only for display.

The supplied dataset is a limited GK slice, not a complete SSC CGL paper or all-subject bank. PYQ views explicitly describe it as a question collection rather than complete papers.

## Demo vs production
Student history, bookmarks, coach tasks and admin mutations use browser local storage for demonstration. They are not shared or securely persisted. Login/register are UI demonstrations only. Payments, real authentication, server-side import, database writes, email, audit history, access control and analytics aggregation require backend APIs. Admin UI must not be treated as an authorization boundary.

## Suggested backend contract
- `GET /questions` with filters, pagination
- `POST /questions/import/validate` and `POST /questions/import/commit`
- `PATCH /questions/:qid`
- `POST /question-reports`
- `GET /me`, `PATCH /me`
- `GET /study-plan`, `PATCH /study-plan/tasks/:id`
- `GET /attempts`, `POST /attempts`
- `GET /analytics`
- `GET /admin/users`, `/admin/subscriptions`, `/admin/payments`, `/admin/reports`
- Authentication via secure HttpOnly cookies; role checks and validation on the server.

## Routes
See `src/app/routes.jsx` for the full route list. Unknown routes redirect to the dashboard.
