# Nigerian CGPA API

A small, dependency-light REST API that computes GPA, CGPA, degree classification and multi-semester transcripts on the Nigerian 5.0 grading scale.

![Node.js](https://img.shields.io/badge/Node.js-14%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-CommonJS-F7DF1E?logo=javascript&logoColor=black)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Grading Scale](#grading-scale)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Errors](#errors)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Overview

Nigerian universities grade on a 5-point scale: each course score maps to a letter grade and grade point, grade points are weighted by credit units, and the resulting GPA/CGPA decides the class of degree. This API does those calculations over plain JSON, so a web app, mobile app, bot or script can get consistent results without re-implementing the rules.

It is stateless: nothing is stored, no database is needed, and no authentication is required.

## Features

- Convert a raw score (0–100) to its letter grade, grade point and label
- Classify any GPA/CGPA into its class of degree
- Compute a GPA from a list of courses, using either raw scores or letter grades
- Generate a transcript across many semesters, with a GPA and class per semester plus overall CGPA and class
- Return the whole grading scale and degree-class table as JSON
- Field-level validation messages for bad input
- Built-in HTML documentation page served at `/`
- CORS enabled, so browsers on any origin can call it

## Tech Stack

| Layer | Choice |
| --- | --- |
| Runtime | Node.js |
| Framework | Express 4 (`^4.18.2`) |
| Middleware | `cors`, `express.json()` |
| Dev tooling | `nodemon` (auto-restart in development) |
| Hosting config | `Procfile` (`web: node server.js`) |

## How It Works

Everything lives in one file, `server.js`:

1. **Grading data**: `GRADE_POINTS`, `SCORE_BANDS` and `DEGREE_CLASSES` define the scale (see below).
2. **Helpers**: `validateCourse` checks each course, `processCourse` turns it into a grade and quality points (`gradePoint × credits`), and `gpaToClass` maps a GPA to a class of degree.
3. **Routes**: six JSON endpoints under `/api/v1`, an HTML docs page at `/`, and a JSON 404 for anything else. Every request is logged to the console.

GPA is `total quality points ÷ total credits`, rounded to 2 decimal places. For a transcript, CGPA is computed from the summed credits and quality points of all semesters, not by averaging semester GPAs.

## Grading Scale

These values are taken exactly from `server.js`.

### Score bands

| Score | Grade | Grade point | Label |
| --- | --- | --- | --- |
| 70 – 100 | A | 5.0 | Distinction |
| 60 – 69 | B | 4.0 | Upper Credit |
| 50 – 59 | C | 3.0 | Lower Credit |
| 40 – 49 | D | 2.0 | Pass |
| 0 – 39 | F | 0.0 | Fail |

### Class of degree

| GPA / CGPA | Class |
| --- | --- |
| 4.50 – 5.00 | First Class Honours |
| 3.50 – 4.49 | Second Class Upper |
| 2.40 – 3.49 | Second Class Lower |
| 1.50 – 2.39 | Third Class |
| 1.00 – 1.49 | Pass |
| 0.00 – 0.99 | Fail |

## Prerequisites

- **Node.js 14 or newer**. The code uses optional chaining (`?.`). `package.json` does not pin an `engines` version; a current LTS release (20 or 22) is recommended.
- **npm** (ships with Node.js)
- `curl` or any HTTP client to try the endpoints

## Installation

```bash
# 1. Clone
git clone https://github.com/The-Geek-dev/nigerian-cgpa-api.git
cd nigerian-cgpa-api

# 2. Install dependencies (uses package-lock.json)
npm install

# 3. (Optional) choose a port, see Configuration
export PORT=3000

# 4. Run
npm start
```

You should see:

```
  CGPA Calculator API
  Docs  → http://localhost:3000
  Base  → http://localhost:3000/api/v1
```

## Configuration

| Name | Required | Description | Default |
| --- | --- | --- | --- |
| `PORT` | No | Port the HTTP server listens on | `3000` |

`server.js` reads `process.env` directly and does **not** load `.env` files. Set variables in your shell or hosting platform. `.env.example` lists them for reference.

## Usage

| Command | What it does |
| --- | --- |
| `npm start` | Runs `node server.js` |
| `npm run dev` | Runs `nodemon server.js` (restarts on file changes) |

Open `http://localhost:3000/` in a browser for the built-in HTML docs page. All JSON endpoints live under `http://localhost:3000/api/v1`.

Every successful response includes `"success": true`; every handled error includes `"success": false` and an `error` message.

## API Reference

Base path: `/api/v1`. Request bodies are JSON (`Content-Type: application/json`).

| Method | Path | Purpose |
| --- | --- | --- |
| GET | [`/api/v1/health`](#get-apiv1health) | Health check |
| GET | [`/api/v1/scale`](#get-apiv1scale) | Grading scale and degree classes |
| GET | [`/api/v1/grade/:score`](#get-apiv1gradescore) | Score to grade |
| GET | [`/api/v1/classify/:gpa`](#get-apiv1classifygpa) | GPA to class of degree |
| POST | [`/api/v1/calculate`](#post-apiv1calculate) | GPA from a list of courses |
| POST | [`/api/v1/transcript`](#post-apiv1transcript) | Multi-semester transcript and CGPA |
| GET | `/` | HTML documentation page |

### Course object

Used by `/calculate` and `/transcript`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `code` | string | Yes | Trimmed and upper-cased in the response |
| `credits` | integer | Yes | Must be 1 or more; parsed with `parseInt` |
| `score` | number | One of `score` / `grade` | 0–100. If present, it takes priority over `grade` |
| `grade` | string | One of `score` / `grade` | `A`, `B`, `C`, `D` or `F` (case-insensitive) |
| `title` | string | No | Trimmed; `null` if omitted |

Each processed course comes back as:

```json
{ "title": "...", "code": "...", "credits": 3, "score": 74, "grade": "A", "gradeLabel": "Distinction", "gradePoint": 5, "qualityPoints": 15 }
```

`score` is `null` when the course was given as a letter grade.

---

### `GET /api/v1/health`

Checks that the API is running.

```bash
curl http://localhost:3000/api/v1/health
```

```json
{
  "success": true,
  "status": "ok",
  "version": "v1",
  "scale": "Nigerian 5.0",
  "timestamp": "2026-01-01T12:00:00.000Z"
}
```

`timestamp` is the server's current time in ISO 8601.

---

### `GET /api/v1/scale`

Returns the score bands and degree classes used for every calculation.

```bash
curl http://localhost:3000/api/v1/scale
```

```json
{
  "success": true,
  "gradeBands": [
    { "grade": "A", "points": 5, "min": 70, "max": 100, "label": "Distinction" },
    { "grade": "B", "points": 4, "min": 60, "max": 69, "label": "Upper Credit" },
    { "grade": "C", "points": 3, "min": 50, "max": 59, "label": "Lower Credit" },
    { "grade": "D", "points": 2, "min": 40, "max": 49, "label": "Pass" },
    { "grade": "F", "points": 0, "min": 0, "max": 39, "label": "Fail" }
  ],
  "degreeClasses": [
    { "class": "First Class Honours", "min": 4.5, "max": 5 },
    { "class": "Second Class Upper", "min": 3.5, "max": 4.49 },
    { "class": "Second Class Lower", "min": 2.4, "max": 3.49 },
    { "class": "Third Class", "min": 1.5, "max": 2.39 },
    { "class": "Pass", "min": 1, "max": 1.49 },
    { "class": "Fail", "min": 0, "max": 0.99 }
  ]
}
```

---

### `GET /api/v1/grade/:score`

Converts a raw score to its grade.

| Param | Type | Description |
| --- | --- | --- |
| `score` | number (URL) | Raw score from 0 to 100 |

```bash
curl http://localhost:3000/api/v1/grade/74
```

```json
{ "success": true, "score": 74, "grade": "A", "gradePoint": 5, "label": "Distinction" }
```

A score outside 0–100 (e.g. `/grade/150`) returns `400`:

```json
{ "success": false, "error": "Score must be a number between 0 and 100." }
```

---

### `GET /api/v1/classify/:gpa`

Maps a GPA or CGPA to its class of degree.

| Param | Type | Description |
| --- | --- | --- |
| `gpa` | number (URL) | Value from 0.00 to 5.00 |

```bash
curl http://localhost:3000/api/v1/classify/4.62
```

```json
{ "success": true, "gpa": 4.62, "class": "First Class Honours", "min": 4.5, "max": 5 }
```

A value outside 0–5 returns `400` with `"GPA must be a number between 0.00 and 5.00."`.

---

### `POST /api/v1/calculate`

Computes a GPA and class of degree from a list of courses.

**Body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `courses` | array of [course objects](#course-object) | Yes | At least one course |

```bash
curl -X POST http://localhost:3000/api/v1/calculate \
  -H "Content-Type: application/json" \
  -d '{
    "courses": [
      { "code": "CSC 312", "title": "Data Structures", "credits": 3, "score": 74 },
      { "code": "MTH 301", "title": "Calculus",        "credits": 2, "score": 61 },
      { "code": "GST 211", "title": "Communication",   "credits": 2, "grade": "C" }
    ]
  }'
```

How the result is derived: 74 → A (5 × 3 = 15), 61 → B (4 × 2 = 8), C (3 × 2 = 6). That is 29 quality points over 7 credits = 4.142… → **4.14**, which falls in 3.50 – 4.49.

```json
{
  "success": true,
  "gpa": 4.14,
  "totalCredits": 7,
  "totalQualityPoints": 29,
  "classOfDegree": "Second Class Upper",
  "courses": [
    { "title": "Data Structures", "code": "CSC 312", "credits": 3, "score": 74, "grade": "A", "gradeLabel": "Distinction", "gradePoint": 5, "qualityPoints": 15 },
    { "title": "Calculus", "code": "MTH 301", "credits": 2, "score": 61, "grade": "B", "gradeLabel": "Upper Credit", "gradePoint": 4, "qualityPoints": 8 },
    { "title": "Communication", "code": "GST 211", "credits": 2, "score": null, "grade": "C", "gradeLabel": "Lower Credit", "gradePoint": 3, "qualityPoints": 6 }
  ]
}
```

---

### `POST /api/v1/transcript`

Builds a transcript across several semesters, with a GPA and class per semester and an overall CGPA and class.

**Body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `student` | object | No | Any fields you like (for example `name`, `matric`, `department`, `faculty`, `level`). Echoed back unchanged; `null` if omitted |
| `semesters` | array | Yes | At least one semester |
| `semesters[].label` | string | Yes | e.g. `"100L First Semester"` |
| `semesters[].courses` | array of [course objects](#course-object) | Yes | At least one course |

```bash
curl -X POST http://localhost:3000/api/v1/transcript \
  -H "Content-Type: application/json" \
  -d '{
    "student": { "name": "Jane Doe", "matric": "CSC/2021/001" },
    "semesters": [
      {
        "label": "100L First Semester",
        "courses": [
          { "code": "CSC 101", "credits": 3, "score": 82 },
          { "code": "MTH 101", "credits": 2, "score": 67 }
        ]
      },
      {
        "label": "100L Second Semester",
        "courses": [
          { "code": "CSC 102", "credits": 3, "score": 55 }
        ]
      }
    ]
  }'
```

How the result is derived:

- First semester: 82 → A (5 × 3 = 15), 67 → B (4 × 2 = 8). 23 ÷ 5 = **4.60** → First Class Honours.
- Second semester: 55 → C (3 × 3 = 9). 9 ÷ 3 = **3.00** → Second Class Lower.
- Overall: (23 + 9) ÷ (5 + 3) = 32 ÷ 8 = **4.00** → Second Class Upper.

```json
{
  "success": true,
  "student": { "name": "Jane Doe", "matric": "CSC/2021/001" },
  "cgpa": 4,
  "totalCredits": 8,
  "totalQualityPoints": 32,
  "classOfDegree": "Second Class Upper",
  "semesters": [
    {
      "label": "100L First Semester",
      "gpa": 4.6,
      "credits": 5,
      "qualityPoints": 23,
      "classOfDegree": "First Class Honours",
      "courses": [
        { "title": null, "code": "CSC 101", "credits": 3, "score": 82, "grade": "A", "gradeLabel": "Distinction", "gradePoint": 5, "qualityPoints": 15 },
        { "title": null, "code": "MTH 101", "credits": 2, "score": 67, "grade": "B", "gradeLabel": "Upper Credit", "gradePoint": 4, "qualityPoints": 8 }
      ]
    },
    {
      "label": "100L Second Semester",
      "gpa": 3,
      "credits": 3,
      "qualityPoints": 9,
      "classOfDegree": "Second Class Lower",
      "courses": [
        { "title": null, "code": "CSC 102", "credits": 3, "score": 55, "grade": "C", "gradeLabel": "Lower Credit", "gradePoint": 3, "qualityPoints": 9 }
      ]
    }
  ]
}
```

JSON drops trailing zeros, so `4.00` appears as `4` and `4.60` as `4.6`.

## Errors

| HTTP | When |
| --- | --- |
| `400` | Missing or invalid input. Validation errors list every problem in `details` |
| `404` | Unknown route |
| `500` | Unhandled error; Express returns its default HTML error page (see [Known Limitations](#known-limitations)) |

Validation error example:

```bash
curl -X POST http://localhost:3000/api/v1/calculate \
  -H "Content-Type: application/json" \
  -d '{"courses":[{"code":"CSC 312","credits":3,"score":120}]}'
```

```json
{ "success": false, "error": "Validation failed.", "details": ["courses[0].score must be 0–100"] }
```

Other messages you may see (`i` is the array index):

- `"courses must be a non-empty array."` / `"semesters must be a non-empty array."`
- `"courses[i].code is required"`, `"courses[i].credits must be a positive integer"`
- `"courses[i].grade must be one of: A, B, C, D, F"`
- `"courses[i] must include either a score (0–100) or a grade (A/B/C/D/F)"`
- `"semesters[i].label is required"`, `"semesters[i].courses must be a non-empty array"`
- In transcripts, course errors are prefixed with the semester, e.g. `"semesters[1]: courses[0].code is required"`

Unknown routes return:

```json
{ "success": false, "error": "Cannot GET /api/v1/unknown. See docs at https://nigerian-cgpa.up.railway.app" }
```

## Project Structure

```
nigerian-cgpa-api/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── .env.example        # Environment variable names (PORT)
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE             # MIT
├── Procfile            # web: node server.js
├── README.md
├── package.json        # Scripts and dependencies
├── package-lock.json
└── server.js           # The whole API: grading data, helpers, routes, HTML docs page
```

## Deployment

The repo ships a `Procfile`:

```
web: node server.js
```

Any host that reads Procfiles (for example Railway or Heroku-style platforms) can run it as a web process. The platform provides `PORT`; nothing else needs configuring. The 404 message in `server.js` points to a hosted instance at `https://nigerian-cgpa.up.railway.app`.

On any other server or container, install production dependencies with `npm install --omit=dev` and start with `npm start`.

## Known Limitations

These are true of the current code and make good first issues:

- **Decimal scores between bands.** Bands use whole numbers (B is 60–69, A is 70–100), so a score like `69.5` matches no band. `GET /grade/69.5` returns `400 "Score out of range."`, and the same score inside `/calculate` or `/transcript` passes validation but causes a `500`.
- **GPAs with more than 2 decimals in a gap.** `GET /classify/4.495` falls between 4.49 and 4.50 and comes back as `"Fail"`. `/calculate` and `/transcript` round to 2 decimals first, so they are not affected.
- **Credits are not capped.** Any integer of 1 or more is accepted, and decimals are truncated (`2.5` becomes `2`).
- **Non-string fields.** A non-string `grade` or `title` causes a `500` instead of a validation message.
- **One fixed scale.** There is no `E` grade and no per-institution configuration, so schools with different boundaries are not supported.
- **No auth or rate limiting.** CORS is open to all origins. Put it behind a gateway before exposing it publicly at scale.
- **No automated tests.**
- **Docs page example.** The HTML page at `/` shows a transcript example whose totals (`cgpa 4.25`, `34.0` quality points) don't match what the API returns for that input (`4`, `32`). The examples in this README were computed from the code and checked against it.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the dev workflow, then open an issue or pull request using the templates in `.github/`.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 The-Geek-dev.

## Author

**Austine Okoye**

- GitHub: [@The-Geek-dev](https://github.com/The-Geek-dev)
- LinkedIn: [austine-okoye](https://linkedin.com/in/austine-okoye/)
- Portfolio: [austine-okoye.vercel.app](https://austine-okoye.vercel.app)
- Fiverr: [austine_okoye](https://www.fiverr.com/austine_okoye)
