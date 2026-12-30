# NewsOrbit

NewsOrbit is a Flask dashboard for exploring global events from GDELT.

## Run locally

```powershell
python -m pip install -r requirements.txt
python app.py
```

Open `http://localhost:5000`. The dashboard login uses `DASHBOARD_USER` and
`DASHBOARD_PASS`; set them in the environment before starting the app. For
production, also set `FLASK_SECRET_KEY` to a secure random value. See
`.env.example` for the supported variables and [VERCEL_DEPLOY.md](VERCEL_DEPLOY.md)
for deployment instructions.

## Checks

Run the test suite with:

```powershell
python -m pytest
```

## Project layout

- `app.py`, `templates/`, and `static/` contain the Flask dashboard.
- `gdelt/` contains the local GDELT client used by the app.
- `data/` contains the schemas and test fixtures used by the GDELT client.
- `tests/` contains the client test suite.
