# EduRisk Analytics API — Labs 08 & 09

A small FastAPI backend that serves student risk data for the EduRisk Analytics
project. The data is kept in a Python list inside `main.py` (no database), so the
whole API can be read and explained line by line.

- **Lab 08** — GET routing and JSON responses: path parameters, query parameters.
- **Lab 09** — a POST endpoint with request-body validation using a Pydantic model.

## Requirements

- Python 3.10 or newer (the code uses the `str | None` type syntax)
- The packages listed in `requirements.txt` (FastAPI + Uvicorn + Pydantic)

## How to run

From the project folder:

```powershell
# 1. activate the virtual environment (Windows PowerShell)
.venv\Scripts\Activate.ps1

# 2. install the packages (first time only)
pip install -r requirements.txt

# 3. start the server with auto-reload
uvicorn main:app --reload
```

The server then runs at <http://127.0.0.1:8000>.
Interactive Swagger documentation is at <http://127.0.0.1:8000/docs>.

## Endpoints

| Method | Path | What it returns |
| --- | --- | --- |
| GET | `/` | A status message and the list of available endpoints |
| GET | `/students` | All students, plus a count |
| GET | `/summary` | Total students, average score, average attendance, number of high-risk students |
| GET | `/students/{student_id}` | One student by id, e.g. `S001`; an error message if the id is not found |
| GET | `/courses/{course_name}` | All students on one course, e.g. `Python` (case-insensitive) |
| GET | `/filter-students` | Students filtered by the optional query parameters `course` and `risk_level` |
| POST | `/risk-check` | Works out a risk level from numbers sent in the request body (Lab 09) |
| GET | `/docs` | Swagger UI (generated automatically by FastAPI) |

### Example URLs (GET)

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/students
http://127.0.0.1:8000/students/S001
http://127.0.0.1:8000/summary
http://127.0.0.1:8000/courses/Python
http://127.0.0.1:8000/filter-students?course=Web%20App&risk_level=High%20Risk
http://127.0.0.1:8000/docs
```

### Example response

`GET /students/S001`

```json
{
  "status": "success",
  "student": {
    "student_id": "S001",
    "student_name": "Sok Dara",
    "course": "Web App",
    "score": 68,
    "attendance": 90,
    "study_hours": 12,
    "risk_level": "Low Risk"
  }
}
```

Every response includes a `"status"` field (`"success"` or `"error"`) so the
frontend can check the result before reading the data.

## POST /risk-check (Lab 09)

A GET endpoint can only read data that is already stored. This POST endpoint
takes new numbers in the **request body** and works out a risk level from them.
Nothing is saved — the answer is calculated and returned.

### Request body

The body is validated by the `RiskCheckRequest` Pydantic model, so a bad request
is rejected before the endpoint code runs.

| Field | Type | Rule |
| --- | --- | --- |
| `student_name` | string | required, at least 1 character |
| `course` | string | required, at least 1 character |
| `score` | integer | required, 0–100 |
| `attendance` | integer | required, 0–100 |
| `study_hours` | integer | required, 0 or more |
| `notes` | string | optional, defaults to `null` |

### How the risk level is decided

The first rule that matches wins:

| Condition | Risk level |
| --- | --- |
| `score` below 60 **or** `attendance` below 70 | High Risk |
| `score` below 75 **or** `attendance` below 80 | Medium Risk |
| anything else | Low Risk |

These rules apply to `/risk-check` only. The `risk_level` stored in the
`students` list is hand-written sample data and is not recalculated from it.

### Trying it out

The easiest way is <http://127.0.0.1:8000/docs> → **POST /risk-check** →
*Try it out* → paste the body → *Execute*.

From PowerShell:

```powershell
Invoke-RestMethod -Uri http://127.0.0.1:8000/risk-check -Method Post `
  -ContentType "application/json" `
  -Body '{"student_name":"Chan Sophea","course":"Python","score":68,"attendance":75,"study_hours":8}'
```

Request:

```json
{
  "student_name": "Chan Sophea",
  "course": "Python",
  "score": 68,
  "attendance": 75,
  "study_hours": 8,
  "notes": "improving"
}
```

Response:

```json
{
  "status": "success",
  "student_name": "Chan Sophea",
  "course": "Python",
  "score": 68,
  "attendance": 75,
  "study_hours": 8,
  "risk_level": "Medium Risk",
  "message": "Student may need additional monitoring.",
  "recommendation": "Encourage study planning and follow-up.",
  "notes": "improving"
}
```

### When the body is wrong

FastAPI answers with HTTP **422 Unprocessable Entity** and says which field is
at fault. No extra code is needed — the model does it.

| Problem | What the error says |
| --- | --- |
| `"score": 150` | `score` — Input should be less than or equal to 100 |
| `score` left out | `score` — Field required |

## Data fields

Each student record in the `students` list has these keys:

| Field | Meaning |
| --- | --- |
| `student_id` | Unique id, e.g. `S003` |
| `student_name` | Student name |
| `course` | Course name: `Web App`, `Python` or `Statistics` |
| `score` | Exam score out of 100 |
| `attendance` | Attendance percentage |
| `study_hours` | Study hours per week |
| `risk_level` | `Low Risk`, `Medium Risk` or `High Risk` |

## Screenshots

### Lab 08 — GET endpoints

Home endpoint:

![Home endpoint](screenshots/home_endpoint.png)

All students:

![Students endpoint](screenshots/students_endpoint.png.png)

One student by id:

![Student detail endpoint](screenshots/student_detail_endpoint.png)

Filtering by course and risk level:

![Filter endpoint](screenshots/filter_endpoint.png)

Swagger documentation:

![Swagger docs](screenshots/swagger_docs.png)

### Lab 09 — POST /risk-check

The endpoint in Swagger UI:

![Risk check in Swagger](screenshots/lab09_swagger_risk_check.png)

A valid request returning Low Risk:

![Valid low risk](screenshots/lab09_valid_low_risk.png)

A valid request returning Medium Risk:

![Valid medium risk](screenshots/lab09_valid_medium_risk.png)

A valid request returning High Risk:

![Valid high risk](screenshots/lab09_valid_high_risk.png)

A score outside 0–100 is rejected with 422:

![Invalid score 422](screenshots/lab09_invalid_score_422.png)

A missing required field is rejected with 422:

![Missing field 422](screenshots/lab09_missing_field_422.png)

## Project structure

```text
EduRiskAnalysis-backend/
├── main.py            # the whole API: request model + data list + endpoints
├── requirements.txt   # package versions
├── screenshots/       # proof the endpoints work
└── README.md
```
## Lab 10 Update: Database Integration

In Lab 10, this backend was extended with SQLite database integration using SQLAlchemy.

## Database

```text
SQLite database file:
edurisk.db
```

## New Database Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/db/students` | Read all students from database |
| GET | `/db/students/{student_id}` | Read one student from database |
| POST | `/db/students` | Add a new student to database |

## New Student Request Body

```json
{
  "student_id": "S006",
  "student_name": "Srey Neang",
  "course": "Web App",
  "score": 78,
  "attendance": 82,
  "study_hours": 9,
  "risk_level": "Low Risk"
}
```

## Validation Rules

| Field | Type | Rule |
|---|---|---|
| `student_id` | string | required, unique |
| `student_name` | string | required, not empty |
| `course` | string | required, not empty |
| `score` | integer | 0 to 100 |
| `attendance` | integer | 0 to 100 |
| `study_hours` | integer | 0 or greater |
| `risk_level` | string | required |

## Swagger Documentation

```text
http://127.0.0.1:8000/docs