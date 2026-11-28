# PlanetView

**Watch the infrared sky change.** Type in a star's name or a spot in the sky, and PlanetView finds every NASA SPHEREx image of it and plays them like a flipbook, so anything that moved or changed stands out.

**[Open the live app](https://openatlas-dvb8.onrender.com)** · Part of the **OpenAtlas** project: free, open-source tools · [GNU AGPL-3.0](LICENSE)

![PlanetView's light curve view for the brown dwarf WISE 0855, with blink, stack and difference cutouts](docs/images/planetview-light-curve.jpg)

> PlanetView started as **OpenAtlas**, a NASA Space Apps Challenge 2026 entry. The app itself still carries that name; OpenAtlas is now the name of the wider project.

## What you can do

| Page | What it's for |
| --- | --- |
| **Viewer** | Pick a target by name or RA/Dec and play its SPHEREx exposures as a **blink** animation, a median **stack**, or a **difference** image (pair, median or range). Overlay Gaia DR3 stars (with proper motion) and AllWISE sources, hover for pixel values, and export the animation as a GIF. |
| **Analysis** | Aperture photometry on every exposure: a **light curve** over time and a **spectrum** across SPHEREx's 102 wavelength channels, per detector. Automatic candidates for moving and variable sources. |
| **Data** | An interactive sky map around the target (Aladin Lite), the data release in use, and the test objects. |
| **Gallery** | SPHEREx's first-light images, and what one exposure contains. |
| **Learn** | How to hunt for moving objects, and a plain-language glossary of every term in the viewer. |
| **About** | The project, the data and the credits. |

Every view has its own URL, so it can be shared or embedded:

```
https://openatlas-dvb8.onrender.com/?ra=133.79513&dec=-7.24515&fov=6&mode=blink&name=WISE+0855
```

`ra`/`dec` are in degrees, `fov` is the field width in arcminutes, `mode` is `blink`, `stack` or `diff`, and `coll` picks the data release.

### Try these

| Object | Why it's interesting | Link |
| --- | --- | --- |
| Barnard's Star | Fastest-moving star in our sky | [open](https://openatlas-dvb8.onrender.com/?ra=269.452&dec=4.693&fov=6&mode=blink&name=Barnard%27s+Star) |
| WISE 0855−0714 | Coldest known brown dwarf, bright in infrared | [open](https://openatlas-dvb8.onrender.com/?ra=133.79513&dec=-7.24515&fov=6&mode=blink&name=WISE+0855) |
| Proxima Centauri | Nearest star, large proper motion | [open](https://openatlas-dvb8.onrender.com/?ra=217.429&dec=-62.681&fov=6&mode=blink&name=Proxima+Centauri) |
| Andromeda (M31) | Extended galaxy, best as a stack | [open](https://openatlas-dvb8.onrender.com/?ra=10.685&dec=41.269&fov=6&mode=stack&name=M31) |
| Galactic Center | Very crowded star field | [open](https://openatlas-dvb8.onrender.com/?ra=266.405&dec=-29.0&fov=6&mode=blink&name=Galactic+Center) |

The first look at a new position can take about a minute while cutouts download from IRSA; after that it's cached. The free hosting also sleeps when idle, so the very first visit may be slow.

## How it works

1. **Resolve.** Names go through CDS Sesame (proper motion applied); coordinates are used as given.
2. **Discover.** The backend asks NASA/IPAC IRSA (SIA2) for every SPHEREx exposure covering the position, one row per detector. Nothing is hard-coded, so new data releases show up without code changes.
3. **Cut out.** Small cutouts are downloaded (4 in parallel by default) and aligned on the target with their WCS.
4. **Render and measure.** Each frame becomes a PNG with a chosen stretch and pixel-flag mask; stacks, differences, photometry and mover candidates are computed from the same cutouts.
5. **Cache.** Query results, cutouts and PNGs are cached on disk, so repeat views are fast.

**Stack:** Python 3.12, FastAPI, Astropy, NumPy, SciPy and Pillow on the backend; React 19, Vite and Aladin Lite on the frontend.

## Run it locally

You need Python 3.12 and Node.js 22 (the versions production uses).

```bash
# backend: http://localhost:8000
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

```bash
# frontend: http://localhost:3000 (proxies /api to the backend)
cd frontend
npm install
npm run dev
```

Then open http://localhost:3000.

To run it the way production does (one port, built frontend):

```bash
cd frontend && npm ci && npm run build && cd ..
(cd backend && uvicorn main:app --port 8000 &)
OPENATLAS_ROOT=frontend/dist python deploy/serve.py 8080   # http://localhost:8080
```

Settings such as the cache folder and download parallelism are environment variables, listed in [`deploy/README.md`](deploy/README.md#environment-variables).

## Deployment

The live app runs on **Render** (free web service, Frankfurt), deployed automatically from `main`:

- build: `pip install -r backend/requirements.txt && cd frontend && npm ci && npm run build`
- start: uvicorn on `127.0.0.1:8000`, the demo-target cache warm-up, then `python deploy/serve.py $PORT`, which serves the site and proxies `/api`
- health check: `/api/health` (answers `GET` and `HEAD`, for uptime monitors)

The [`keepalive`](.github/workflows/keepalive.yml) workflow visits the site every 10 minutes so the free instance doesn't sleep; set the repository variable `SPACE_URL` to turn it on. Other setups (a Hugging Face Space, a Windows host) are in [`deploy/`](deploy/README.md).

## API

All endpoints are `GET`. `fov` is the full field width in arcminutes.

| Endpoint | Returns |
| --- | --- |
| `/api/health` | Status and data releases |
| `/api/releases` | Selectable SPHEREx collections |
| `/api/flags` | SPHEREx pixel-flag classes and bits |
| `/api/resolve?name=` | RA/Dec for an object name |
| `/api/frames?ra&dec&collection` | Exposures covering the position |
| `/api/frame/{id}?ra&dec&fov&stretch&flags&mask&size` | Aligned PNG cutout |
| `/api/frame/{id}/values?ra&dec&fov` | 128×128 pixel values for the cursor readout |
| `/api/photometry?ra&dec&ids` | Aperture photometry per frame (light curve, spectrum) |
| `/api/stack?ra&dec&fov&ids&stretch` | Median stack PNG |
| `/api/diff?ra&dec&fov&ids&op&a&b` | Difference PNG (`op` = `pair`, `median` or `range`) |
| `/api/candidates?ra&dec&fov&ids` | Moving and variable source candidates |
| `/api/export.gif?ra&dec&fov&ids` | Animated GIF |
| `/api/gaia?ra&dec&fov` | Gaia DR3 sources with proper motions |
| `/api/wise?ra&dec&fov` | AllWISE sources |

## Project layout

```
backend/        FastAPI app
  main.py         endpoints
  spherex.py      IRSA discovery, cutouts, rendering, stacks and differences
  analysis.py     photometry and mover/variable candidates
  catalogs.py     Gaia DR3 and AllWISE queries
frontend/       React + Vite app
  src/pages/      Viewer, Analysis, Data, Gallery, Learn, About
  src/components/ sky view, charts, Aladin Lite, layout
  src/lib/        API client, astronomy helpers, glossary
deploy/         serve.py (site + /api proxy), Hugging Face and Windows setups
docs/           design files and README images
sprint-reports/ the four hackathon sprint reports
```

## Data and credits

- **SPHEREx** Data Release 1 (default) and the earlier Quick Releases, NASA/IPAC Infrared Science Archive (IRSA). DR1: [doi:10.26131/IRSA652](https://doi.org/10.26131/IRSA652)
- **Gaia DR3**, ESA, Gaia Collaboration (2022)
- **AllWISE**, via IRSA, Cutri et al. (2013)
- **Sesame / SIMBAD**, CDS, Strasbourg, for name lookup
- **Aladin Lite**, CDS, for the all-sky view

PlanetView is an independent project and is not affiliated with or endorsed by NASA.

## History

PlanetView was built by team **dreamlyfters** at the **NASA Space Apps Challenge Niğde 2026** (14–15 November), for the *Planet X and SPHEREx* challenge, in four Scrum sprints. The reports are in [`sprint-reports/`](sprint-reports/). After the hackathon it became the first project of OpenAtlas, a home for free, open-source tools founded by a high school student.

Bug reports and ideas are welcome in [Issues](https://github.com/freedomwarriorx86/OpenAtlas-PlanetView/issues).

## License

GNU Affero General Public License v3.0 or later. See [LICENSE](LICENSE).
