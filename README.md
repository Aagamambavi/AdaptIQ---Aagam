# AdaptIQ career platform

Track job opportunities and practice interviews tailored to a resume and job
description. The public interview studio provides editable practice questions
and lets you review each recorded answer as silent video or audio only.
With the review service configured, it can also provide timestamped coaching.

The separate career dashboard uses Google sign-in and lets users track jobs
and explicitly save interview sessions. Recordings in the public studio are
temporary and are released as you advance through or finish the interview.

## Run the public interview studio locally

Use Node.js 22 or newer. From the repository root, run:

```bash
npm ci
npm run build:review
npm run preview:public
```

Open [the homepage](http://127.0.0.1:4175) or
[the interview studio](http://127.0.0.1:4175/interview). The default local
preview uses template-based questions and needs no Google account, `.env`
file, or API key. Use sample job and resume text. Allow camera and microphone
access if you want to record an answer.

The build writes the public site to `data/review-public/` and regenerates the
tracked `index.html` from `marketing/`. Press `Ctrl+C` to stop the preview.

Firebase Hosting serves the generated public site. For hosted coaching, see
the [Jev review service guide](deploy/jev-review.md). The checked-in
`.firebaserc` and studio sign-in code reference the original Firebase project.
A separate fork deployment needs its own Firebase configuration, updated
studio project references, and a review service configured for that same project.

## AWS architecture

- EC2: Node.js API and frontend behind HTTPS Nginx.
- RDS PostgreSQL: users, sessions, jobs, generated questions, and answer metadata.
- S3: private resume attachments.
- Private persistent EC2/EBS directory: saved answer recordings.
- Gemini: backend question generation and optional Live voice practice with short-lived tokens.

See [deployment instructions](deploy/README.md) and [.env.example](.env.example)
for configuration. AWS resources and credentials are not included or provisioned
automatically. The schema currently targets PostgreSQL, not MySQL.

## AWS dashboard development

Use Node.js 22+ and PostgreSQL. Install with `npm ci`, copy `.env.example` to
`.env`, configure the database and service credentials, run `npm run migrate`,
then `npm start`. Open `http://localhost:3000/career.html`. Google sign-in
requires a web OAuth client with `http://localhost:3000` as an authorized
JavaScript origin. Camera access requires localhost or HTTPS.

`npm test` runs the retained 27 sensor/scoring tests and API integration tests
using embedded PostgreSQL (PGlite), with Google, S3, and model responses mocked.
Those tests do not verify live AWS credentials, actual Gemini audio, camera
capture, or browser playback. Test those on the HTTPS deployment before release.

## Studio checks

```bash
npm run test:review
node --test design/questions.test.mjs
```

These checks cover guided playback, the review API, and template-based
question generation. Live Google sign-in, recording, and Jev coaching require
separate end-to-end verification.

## Source map

| Path | Purpose |
| --- | --- |
| `marketing/`, `index.html` | Public homepage source and generated HTML |
| `design/` | Interview setup, recording, guided playback, and review |
| `auth.js` | Career dashboard Google sign-in integration |
| `career.html`, `career.css`, `career.js` | Dashboard, jobs, recorded interviews and saved reviews |
| `career-sensors.js`, `metrics-math.js` | Retained production eye/voice analysis and shared math |
| `live.js`, `pcm-worklet.js` | Optional Gemini Live microphone input and audio playback |
| `server/` | Authentication, RDS schema, question generation, S3, recording and review APIs |
| `deploy/` | EC2 service, Nginx and deployment guide |
| `tests/` | Sensor and API verification |
| `app.html`, `ui.js`, `platform.js`, `tracker.js`, `resume-worker.js` | Previous application, retained during migration |
| `perception/`, `integration/` | Older standalone modules and test harnesses |

The full Node server redirects `/app.html` to `/career.html`. In the Firebase
public build, `/app.html` serves the homepage and `/interview` opens the studio.
`career-sensors.js` was extracted from the newer inline sensor implementation.
The older standalone sensor file has different formulas. Prior
localStorage/Firebase data is not migrated automatically.

Originally built by Sneh Bhatt, Aagam Ambavi, Mayukha Ajeesh Ramsha Nath, and
Rishab Mohandoss at the Claude NJIT Hackathon 2026.