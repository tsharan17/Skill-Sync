<div align="center">

<img src="docs/images/banner.svg" alt="Skill Sync" width="100%">

# Skill Sync

## ***"Hire for the work people have done, not the keywords they typed"***

**Upload a resume, let AI score each skill by the evidence behind it, and see how well you match a job.**<br>
Candidates get a skill profile. Companies get a live list of applicants.

![React: 18](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)
![Vite: 6](https://img.shields.io/badge/Vite-6-646cff?logo=vite&logoColor=white)
![Firebase: Auth and Firestore](https://img.shields.io/badge/Firebase-Auth%20and%20Firestore-ffca28?logo=firebase&logoColor=white)
![AI: Gemini 2.0 Flash](https://img.shields.io/badge/AI-Gemini%202.0%20Flash-4285f4?logo=googlegemini&logoColor=white)
![awards: 1st prize](https://img.shields.io/badge/awards-1st%20prize-d4a017)

**[How it works](#how-it-works)** · **[Features](#features)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>📄 Upload</h3><sub>The PDF is read in your browser</sub></td>
    <td align="center" width="25%"><h3>🧾 Prove it</h3><sub>Projects, certificates and courses become evidence</sub></td>
    <td align="center" width="25%"><h3>📊 Score</h3><sub>Every skill from 1 to 100, with the reason</sub></td>
    <td align="center" width="25%"><h3>🤝 Match</h3><sub>See strengths and gaps for each job</sub></td>
  </tr>
</table>

> **What makes it different:** a filter asks *“is the word on the page?”* Skill Sync asks *“what did you build with it, and how hard was it?”*

</div>

---

## Contents

[Achievements](#achievements) · [The problem](#the-problem) · [How it works](#how-it-works) · [Features](#features) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not finished](#what-is-and-is-not-finished) · [Team](#team) · [Tech stack](#tech-stack) · [Licence](#licence)

## Achievements

🥇 **1st prize**, Krithoathon software hackathon, VNR VJIET (2026), for matching people by portfolio instead of ATS filters

## The problem

> [!IMPORTANT]
> Applicant tracking systems reward the right keywords. Someone who has built real things but describes them differently is filtered out
> before a person ever looks.

## How it works

```mermaid
flowchart LR
    R([Resume PDF]) --> T[Text extracted<br/>in the browser]
    T --> G1[Gemini:<br/>structured profile]
    G1 --> P[Candidate edits<br/>and adds detail]
    P --> G2[Gemini: scores<br/>skills by evidence]
    G2 --> S([Skill profile +<br/>Sync Score])
    S --> J[Job list and<br/>match result]
    S --> F[(Firestore)]
    F --> C([Company dashboard<br/>updates live])
```

### How a skill is scored

| Evidence | Points |
|---|---|
| Used in an advanced / intermediate / beginner project | 50 / 35 / 20 |
| Certificate or course grade: 90%+ / pass / low | 30 / 15 / 5 |
| Each extra kind of source | +5 |
| Only listed, nothing to back it | 10 to 20 |

The rubric is given to the model as instructions, so scores can vary a little between runs. Levels: **Expert** 80+, **Proficient** 60+, **Intermediate** 40+,
**Beginner** below that. Your **Sync Score** is the average.

### How a job match works

`match = required skills you have ÷ required skills × 100`, comparing names exactly and ignoring capitals. The result lists your strengths and what to develop.

## Features

| For candidates | For companies |
|---|---|
| Resume upload with AI parsing | Applicants appear live as they finish |
| Editor for projects, certificates, courses, college subjects and skills | Filter by job opening |
| Skill cards with evidence, level and domain | Match percentage and full profile |
| Suggestions for improving scores | Demo applicants when none exist yet |
| Job search with location filter | |

## Run it yourself

You need Node.js 18+, a Firebase project and a free [Gemini API key](https://aistudio.google.com).

```bash
npm install
echo "VITE_GEMINI_API_KEY=your_key" > .env
npm run dev
```

**Firebase:** follow [FIREBASE_SETUP.md](FIREBASE_SETUP.md) to turn on Email/Password sign-in and Firestore, put your configuration in
`src/lib/firebase.js`, and publish `firestore.rules`.

> [!WARNING]
> The `apiKey` in `src/lib/firebase.js` is blank on purpose. **Until you fill it in, the app shows an empty page.**

<details>
<summary><b>Which AI key do I need?</b></summary>

Only **Gemini**. The helper is named `claudeApi.js` and the setup guide mentions Anthropic and Sarvam keys, but the current code sends every AI request to
`gemini-2.0-flash`. The Sarvam chat helper is still there but unused; that file is used only for reading PDFs. Long resumes are cut to about 12,000 characters, and rate limits are retried twice.

</details>

<details>
<summary><b>What is stored in Firestore</b></summary>

```
users/{uid}/meta/profile         role, email
users/{uid}/portfolio/data       name, email, skills, projects, certifications, courses, resumeText
users/{uid}/skillScores/latest   scored skills
applicants/{uid}                 name, Sync Score, skills, profile
```

Only you can read and write your own `users` data. Any signed-in user can read `applicants`.

</details>

## Repository map

| Path | What is in it |
|---|---|
| `src/pages/` | Login, upload, portfolio, analysis, jobs, match and company screens |
| `src/lib/claudeApi.js` | Gemini client with retries |
| `src/lib/sarvamApi.js` | PDF reading (and an unused chat helper) |
| `src/lib/firebase.js` | Sign-in and database |
| `src/data/jobs.js` | Sample jobs |
| `firestore.rules` | Security rules |

## What is and is not finished

| Piece | Status |
|---|---|
| Build | `npm run build` succeeds (checked 22 Dec 2026) |
| Job listings | **10 sample jobs** written into the code. They use real company names but are not real openings |
| AI job matching | The address is a placeholder (`YOUR_PROJECT_ID`), so the app uses the exact-name comparison above |
| Production | The Gemini proxy exists only in `npm run dev`. A live site needs a server-side proxy, which also keeps the key out of the browser |
| Privacy | Finished profiles, including resume details, are visible to every signed-in user. Tighten this before real use |
| Automated tests | None yet |

## Team

Built by **Team Ketos**.

## Tech stack

React · Vite · Firebase Authentication · Cloud Firestore · Google Gemini · PDF.js

## Licence

No licence file is included yet, so default copyright applies.
