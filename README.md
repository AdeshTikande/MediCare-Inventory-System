# Medicare+ Medical Inventory Management System

A Django application for managing medicine inventory, sales, and reports.

## Run locally

Requires Python 3.12 or newer.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export DEBUG=true
export SECRET_KEY='local-only-secret'
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open `http://127.0.0.1:8000/`. Local development uses `db.sqlite3`; it is not the production database.

## Deploy to Render

The repository includes a Render Blueprint in `render.yaml`.

1. Create a PostgreSQL database in Render. Choose a plan appropriate for the app's required data retention; database plans and persistence terms are set by Render.
2. In Render, create a Blueprint from this repository and provide the database's **Internal Database URL** as `DATABASE_URL` when prompted. Keep the web service and database in the same region.
3. Deploy. The Blueprint generates a `SECRET_KEY`, collects static files, runs database migrations, and starts the Django app with Gunicorn.
4. After the first deploy, open the web service Shell and run `python manage.py createsuperuser` to create your own login.

The app intentionally refuses to start in production without `SECRET_KEY` and `DATABASE_URL`. The committed SQLite database is not copied into PostgreSQL; migrate any data you need separately before using the new service.

## Security

Never commit production secrets or credentials. Previously published sample admin credentials and a Django secret should be treated as compromised: change the affected account password and replace any reused secret. Removing them from the current files does not remove them from Git history.
