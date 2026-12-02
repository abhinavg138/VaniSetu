# VaniSetu

> **Vernacular Classroom Learning, Translation & Assessment Prototype (SIH 2026)**

VaniSetu is a client-side web prototype designed to help teachers and primary-school students bridge classroom instruction between regional/national languages (`Hindi`, `Bengali`, `Odia`, `English`) and tribal mother tongues such as `Santhali` (supporting **Ol Chiki** script and Roman phonetics).

> [!NOTE]
> **Current Status:** VaniSetu is a static client-side UI/UX prototype (`HTML5` / `CSS3` / Vanilla ES6 Modules). All classroom records, vocabulary, lesson plans, and translations currently run locally via in-memory mock data, a built-in dictionary, `localStorage` persistence, and the browser Web Speech API — there is no live backend server or public deployment yet.

---

## Problem Statement

Primary-school learners from tribal and vernacular language backgrounds often encounter a comprehension gap when classroom textbooks and instruction are delivered exclusively in state or national languages. Teachers need a lightweight classroom workspace to translate core concepts, deliver bilingual lesson aids, and review comprehension without complex software setup.

---

## Features Supported by Current Code

- **Dual Role Workspace (`js/pages/login.js`, `js/api.js`):** Switch between **Teacher** and **Student** views with `localStorage`-persisted state (`vani_role`, `vani_active_class`, `vani_active_student`).
- **Classwise Dashboard & Analytics (`js/pages/dashboard.js`, `js/data.js`):** Supports `Class 3`, `Class 4`, and `Class 5` cohorts with subject understanding metrics and lesson schedules.
- **Live Vernacular Translation & Speech (`js/pages/translate.js`):**
  - Source/target language selector and quick swap (`Hindi`, `English`, `Bengali`, `Odia`, `Santhali` in Ol Chiki & Roman).
  - Browser `SpeechRecognition` input and `SpeechSynthesis` playback (`speakText` / `stopSpeech` in `js/components.js`) with adjustable speech rate.
  - Dictionary-backed concept translation (`photosynthesis`, `subtraction`, `solar system`, `water cycle` in `js/api.js`) and quick classroom phrase helpers.
- **Bilingual Learning & Worksheets (`js/pages/learn.js`):** Classwise lesson plans, bilingual bridges, and printable/structured worksheet views.
- **Assessment & Student Review (`js/pages/assessment.js`, `js/pages/students.js`, `js/pages/student.js`):** Track student comprehension indices, create/review classwise assessments, and inspect individual student submissions.
- **Light & Dark Theme (`css/style.css`, `js/components.js`):** Responsive layout (`css/responsive.css`) with persisted dark-mode toggle.

---

## Screenshots & Demo

- **Live Demo:** *Not yet deployed.*
- **Screenshots:** *No screenshots committed yet. Run locally via `npm run dev` to preview the Teacher and Student workspaces.*

---

## Setup & Verification

### Prerequisites
- Node.js `18+` and `npm`

### Run Locally
```bash
git clone https://github.com/abhinavg138/VaniSetu.git
cd VaniSetu
npm install
npm run dev
```

Then open `http://localhost:3000`.

### Verify Syntax
```bash
npm run lint
```
*(Runs `node -c` across all 14 JavaScript modules in `js/`.)*

---

## Honest Project Status & Limitations

- **Client-side simulation only:** `js/api.js` and `js/data.js` store sample classrooms, students, and translations in browser memory and `localStorage`.
- **AI Studio scaffolding present:** `.env.example` and `metadata.json` contain placeholder `GEMINI_API_KEY` / `MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API` declarations, but no external Gemini or backend `fetch()` calls are wired in `js/` yet.
- **Browser speech API dependency:** Microphone dictation and text-to-speech depend on browser `SpeechRecognition` / `speechSynthesis` support and installed OS voices.
- **No automated unit tests yet:** Only JavaScript syntax verification (`npm run lint`) is currently configured.
