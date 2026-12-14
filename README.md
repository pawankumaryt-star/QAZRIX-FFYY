# QAZRIX FF

Railway-ready project package. All runtime files (`app.py`, `requirements.txt`, `railway.json`, templates and assets) are at the repository root.

## Admin password

Default admin password: `pawanbro123`. For a private deployment, add this Railway Variable:

- Key: `ADMIN_PASSWORD`
- Value: your chosen private password (use `pawanbro123` if you want to keep the current password).

The environment variable overrides the fallback. Do not commit a `.env` file or publish your password. The admin account hash is synchronized from this setting when user data is loaded.

## Railway deployment

1. Extract this ZIP and upload its CONTENTS directly to the root of your GitHub repository. Do not put them inside another `Guild-glory--main` folder.
2. In Railway, deploy that GitHub repository. Railway should detect the root `requirements.txt` and `railway.json`.
3. In Service → Variables, add `ADMIN_PASSWORD` with value `pawanbro123`. Railway provides `PORT` automatically.
4. Optional persistence: create a Railway Volume mounted at `/data` and set `DATA_DIR=/data`.
5. Redeploy and inspect Deploy Logs.

## Start command

`python app.py`
