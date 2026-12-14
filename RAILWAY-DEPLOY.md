# Railway deployment

The project is packaged with `app.py`, `requirements.txt`, `railway.json`, templates and assets at repository root. Railway uses the included Nixpacks build configuration and `python app.py` start command. Railway supplies `PORT` automatically.

Set Service → Variables → `ADMIN_PASSWORD` = `pawanbro123`. The application also has this fallback so a missing variable does not cause an immediate KeyError during startup; the variable should still be configured privately for production.

Optional persistence: mount a Railway Volume at `/data` and set `DATA_DIR=/data`.
