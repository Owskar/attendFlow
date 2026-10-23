# attendFlow

A Flask-based attendance management application with staff, student, and attendance data models. The project uses Flask-SQLAlchemy and Flask-Login and includes deployment configuration for Render.

## Requirements

- Python
- Dependencies listed in `requirements.txt`

## Run locally

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

On macOS or Linux, activate the environment with `source .venv/bin/activate`. Keep configuration values and secrets out of source control; see the project configuration files before deploying.