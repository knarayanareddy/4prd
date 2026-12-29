# Harness (Phase 0 + sittings 7–8)

Shared runtime for ListGuard / ClauseWindow / MenuMind / Exhibit (pack layer).

Spec sources of truth (do not contradict):

- `../specs/constitution.md`
- `../specs/shared/harness.md`
- `../specs/design/MASTER.md`
- `../specs/security/owasp-threat-model.md`

Skins live under `skins/`: `stub`, `menumind`, `listguard`, `clausewindow`, and `exhibit`. Set `SKIN` to one value.

## Run

```bash
cd app
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env   # add DEMO_TOKEN and TF keys when you have them
uvicorn web.app:app --host 127.0.0.1 --port 8000
```

`GET /health` → `ok`  
`GET /` → operator chrome (paper/ink, no purple)  
`POST /jobs` JSON `{"title":"…","description":"…"}` — **no URL fetch**

## Tests

```bash
cd app && pytest -q
```

## Tuesday

Implement **one** skin from `specs/<skin>/tasks.md` starting at T12. Do not restyle `web/static/app.css` without editing `specs/design/MASTER.md` first.

## Security notes

- Bind to `127.0.0.1` for local use. Put a reverse proxy in front for public previews and set `DEMO_TOKEN`.
- If `ENV=prod` or `ENV=production`, POST routes return HTTP 503 when `DEMO_TOKEN` is unset. Token checks use constant-time comparison.
- Rate limiting keys on the socket peer address unless `TRUST_PROXY=1` is set behind a trusted proxy.
- Uploaded files are capped by `UPLOAD_BYTES`, checked by magic bytes, and HTML/polyglot files are rejected.
- `app/evals/receipts.sqlite` is runtime state and is not tracked in git.
