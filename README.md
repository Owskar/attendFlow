# attendFlow

A Flask attendance system for a college department. Staff mark attendance by division and subject, view reports, and see which students have dropped below 75%.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)

## Features

- Staff login with hashed passwords
- **Dashboard:** total students, divisions, today's attendance rate and the number of students with low attendance
- **Mark attendance** by division, subject and date; saving again replaces the earlier entry
- **Reports** with each student's sessions, presents, absents and percentage, filtered by division
- **Alerts** for students under 75%, sorted lowest first and marked High, or Critical below 50%

## Run locally

```bash
git clone https://github.com/Owskar/attendFlow.git
cd attendFlow
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:5000. The first start creates an SQLite database with sample students and a default admin account, which is defined in `app.py`. Change its password before you deploy.

## Configuration

| Setting | Where | Default |
|---|---|---|
| `SECRET_KEY` | Environment variable | Set your own in production |
| `DATABASE_URL` | Environment variable | Local SQLite file |
| Divisions, subjects, students per division | `config.py` | A–F, 6 subjects, 40 students |
| Low attendance threshold | `config.py` | 75% |

## Deploy

`render.yaml` and `Procfile` are set up for Render with Gunicorn. For data that must persist, set `DATABASE_URL` to a hosted database, because free instances don't keep local files.
