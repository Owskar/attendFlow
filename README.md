# attendFlow

A Flask-based attendance management application with staff, student, and attendance data models. The project uses Flask-SQLAlchemy and Flask-Login and includes deployment configuration for Render.

## Requirements

- Python
- Dependencies listed in `requirements.txt`

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Keep configuration values and secrets out of source control; see the project configuration files before deploying.