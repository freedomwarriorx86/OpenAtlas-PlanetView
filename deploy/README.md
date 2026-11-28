# Deploying OpenAtlas

The frontend calls the API with relative `/api/...` URLs, so it must be served
from the same origin as the backend. `serve.py` does that: it serves the built
frontend and proxies `/api/*` to uvicorn.

## Render (current deployment)

https://openatlas-dvb8.onrender.com is a free Render web service (Python
runtime, Frankfurt) that redeploys automatically on every push to `main`.

| setting | value |
| --- | --- |
| build command | `pip install -r backend/requirements.txt && cd frontend && npm ci && npm run build` |
| start command | `cd backend && (python -m uvicorn main:app --host 127.0.0.1 --port 8000 &) && cd .. && if [ -f deploy/huggingface/prewarm.py ]; then (python deploy/huggingface/prewarm.py &); fi && python deploy/serve.py $PORT` |
| health check path | `/api/health` |
| env vars | `PYTHON_VERSION=3.12.8`, `NODE_VERSION=22.12.0`, `OPENATLAS_ROOT=frontend/dist`, `OPENATLAS_BACKEND=http://127.0.0.1:8000`, `OPENATLAS_CACHE_DIR=/tmp/openatlas_cache` |

Free instances sleep after 15 minutes without visitors and lose the cache.
`.github/workflows/keepalive.yml` pings the site every 10 minutes once the
repository variable `SPACE_URL` is set.

## Windows host

```bash
# on the build machine
cd frontend && npm ci && npm run build
scp backend/*.py backend/requirements.txt HOST:C:/openatlas/backend/
scp -r frontend/dist/* HOST:C:/openatlas/frontend/
scp deploy/serve.py deploy/windows/start.ps1 HOST:C:/openatlas/
```

```powershell
# on the host, once
python -m venv C:\openatlas\venv
C:\openatlas\venv\Scripts\python -m pip install -r C:\openatlas\backend\requirements.txt
# download cloudflared-windows-amd64.exe to C:\openatlas\cloudflared.exe

# start / restart (add -Tunnel to also start a Cloudflare quick tunnel)
powershell -ExecutionPolicy Bypass -File C:\openatlas\start.ps1 -Tunnel
```

Logs are in `C:\openatlas\logs`, the archive cache in `C:\openatlas\cache`
(safe to delete). Processes do not survive a reboot; run `start.ps1` again.

## Environment variables

| variable | default | purpose |
| --- | --- | --- |
| `OPENATLAS_CACHE_DIR` | system temp `/openatlas_cache` | cutouts, PNGs, query results |
| `OPENATLAS_DOWNLOADS` | `4` | parallel IRSA cutout downloads (IRSA answers 503 above this) |
| `OPENATLAS_ROOT` | `C:\openatlas\frontend` | `serve.py`: directory with the built frontend |
| `OPENATLAS_BACKEND` | `http://127.0.0.1:8000` | `serve.py`: where `/api` is proxied |
| `OPENATLAS_API` | `http://localhost:8000` | `vite` dev server proxy target |
