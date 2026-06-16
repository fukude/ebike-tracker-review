---
layout: default
title: eBike Tracker — Architectural Review
---

# eBike Tracker — Architectural Review Synthesis

**Source material:** 5 domain reviews + 10 cross-responses (Security, Backend, Data, Frontend, DevOps)  
**Date:** 2026-06-16

---

## 1. Executive Summary

The eBike Tracker is a well-built personal analytics tool that punches above its weight: the ingest pipeline correctly handles Bosch's idiosyncratic FIT format, auth is implemented with the right primitives (constant-time comparison, brute-force throttle, startup secret rejection), and the frontend is clean and coherent. The risk profile is dominated by three live infrastructure issues that collectively mean all API traffic can bypass TLS, a lost phone yields full admin access, and the entire ride history can be permanently destroyed in a single `docker compose down -v`. Data correctness is the second significant concern: the `pct_vs_avg` vs-route badge — the most prominent analytics feature on the public dashboard — is silently wrong for routes with few peers due to a self-join bug, and BRouter surface enrichment runs before the split-record merge, degrading subsampling quality. The frontend is the healthiest domain, with only one real visual bug (a missing CSS class on the Progress page heading) and one security pattern to eliminate (`innerHTML` injection in map tooltips). Technical debt is highest in the infrastructure and data-pipeline layers; the backend service layer and frontend are in good shape.

---

## 2. Cross-Cutting Themes

### Theme A — Shared credentials between upload key and admin password
`APP_PASSWORD` and `UPLOAD_API_KEY` are identical in `.env`. Flagged by: Security, DevOps, Backend, Security-on-DevOps. **Consensus:** generate a distinct `UPLOAD_API_KEY` immediately; a compromised iOS Shortcut credential should not grant interactive login, DELETE, or publication management.

### Theme B — Test ports exposed to `0.0.0.0`, bypassing TLS
`docker-compose.yml` binds backend (8818) and frontend (8819) to all host interfaces unconditionally. Flagged by: Security, DevOps. **Consensus:** bind to `127.0.0.1` for dev access or remove both `ports:` stanzas; traffic to NPM travels via the Docker `proxy` network and needs no host port.

### Theme C — Missing GIST spatial index on `track_geom`
`GET /api/rides/` fires `_pct_vs_avg_map` on every request — an O(N²) `ST_DWithin` self-join with no spatial index. Flagged by: Backend, Data, and their cross-responses. **Consensus:** `CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_rides_track_geom ON rides USING GIST (track_geom)` in `main.py` lifespan — idempotent and lock-free.

### Theme D — `pct_vs_avg` self-join includes each ride as its own peer
`rides.py:275–310` has no `AND p.id != r.id` exclusion. Rides with zero true peers pass `HAVING COUNT(*) > 1` via self-match and return `pct_vs_avg = 0.0`, rendering as a green "on par" badge instead of `—`. Flagged by: Backend, Data, Frontend (both cross-responses). **Consensus:** add the exclusion and change `HAVING COUNT(*) > 1` to `HAVING COUNT(*) >= 1`.

### Theme E — `datetime.utcnow()` deprecated, produces naive datetimes
Used in `models/ride.py:88`, `models/publication.py:16–17`, `api/publications.py`, and `api/stats.py:65`. Flagged by: Backend, Data. **Consensus:** replace with `datetime.now(timezone.utc)`; use `server_default=func.now()` for column defaults.

### Theme F — `python-jose` unmaintained, CVE-2024-33663
`requirements.txt` pins `python-jose==3.3.0` (unmaintained since 2021), which has an algorithm confusion CVE. Flagged by: DevOps, Security, Backend. **Consensus:** replace with `PyJWT==2.9.0`.

### Theme G — Blocking I/O in async endpoints
`publications.py:296–302` uses `open()`/`f.write()` synchronously inside `async def`. The correct `aiofiles` pattern is already present in `upload.py`. Flagged by: Backend, Security, both cross-responses. **Consensus:** mechanical one-function swap.

### Theme H — `innerHTML` injection in map tooltip components
`RouteMap.jsx:74` and `PublicationMap.jsx:99/103` build tooltip HTML by string concatenation including user-controlled values. Flagged by: Frontend, Security, DevOps. **Consensus:** replace with `textContent` or a simple `esc()` HTML-escape helper.

---

## 3. Critical / High Priority — Fix Now

1. **Separate `APP_PASSWORD` and `UPLOAD_API_KEY`** — `.env:15–16`. A leaked iOS Shortcut credential currently grants full admin JWT. Run `python3 -c "import secrets; print(secrets.token_urlsafe(32))"`, set a distinct value, update the Shortcut.

2. **Remove `--reload` from production uvicorn** — `backend/Dockerfile:17`. The dev-mode filesystem watcher restarts the process on every upload (writes to `UPLOAD_DIR` trigger it) and blocks graceful SIGTERM shutdown. Fix: `CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]`.

3. **Bind test ports to loopback or remove them** — `docker-compose.yml:47–48, 65–66`. `0.0.0.0` binding exposes the full API plaintext on the public IP, bypassing NPM TLS. Minimum fix: prefix with `127.0.0.1:`.

4. **Add nightly database backup** — No backup mechanism exists. One `docker compose down -v` destroys all ride history permanently. Add a host cron: `docker exec ebike_db pg_dump -U ebike ebike | gzip > /backups/ebike-$(date +%Y%m%d).sql.gz` plus 30-day rotation.

5. **Add GIST spatial index on `track_geom`** — `backend/app/main.py` lifespan block. The `_pct_vs_avg_map` self-join is called on every public page load without spatial indexing — O(N²) full scan. SQL: `CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_rides_track_geom ON rides USING GIST (track_geom)`.

6. **Fix `_pct_vs_avg_map` self-join semantic bug** — `backend/app/api/rides.py:275–310`. Add `AND p.id != r.id`; change `HAVING COUNT(*) > 1` to `HAVING COUNT(*) >= 1`. Solitary-route rides currently show a misleading green "on par" badge instead of `—`.

7. **Replace `python-jose` with `PyJWT`** — `backend/requirements.txt:33`. CVE-2024-33663 on an unmaintained library in the auth path. Swap to `PyJWT==2.9.0`; update `api/auth.py` import and encode/decode calls.

8. **Move BRouter enrichment to after `_merge_split_points`** — `backend/app/services/ingest.py:77–80`. BRouter currently runs on the unmerged (doubled) Bosch point list, halving effective spatial coverage. Fix is a single line reorder.

---

## 4. Medium Priority — Fix Soon

1. **Fix `publications.py` blocking I/O** — `backend/app/api/publications.py:296–302`. Replace `open()`/`f.write()` with `aiofiles`.

2. **Replace `datetime.utcnow()` throughout** — `models/ride.py:88`, `models/publication.py:16–17`, `api/publications.py`, `api/stats.py:65`. Use `datetime.now(timezone.utc)`.

3. **Fix `innerHTML` XSS in map tooltip components** — `frontend/src/components/RouteMap.jsx:74`, `PublicationMap.jsx:99/103`. Add a three-line `esc()` helper or use DOM methods.

4. **Re-derive `avg_speed_kmh`, `avg_power_w`, and `moving_time_s` from track points** — `backend/app/services/ingest.py`. These are currently passed through verbatim from the Bosch session block, which the codebase documents as "unreliable."

5. **Fix surface breakdown formula in `/api/stats/surface`** — `backend/app/api/stats.py:114–134`. `totals[surf] / n` dilutes surface types that appear in only some rides. Use `totals[surf] / counts[surf]` instead.

6. **Set `POSTGRES_PASSWORD` to a non-default value** — `.env:3` (`change_me`). Also extend `_check_secrets` in `main.py` to reject the default.

7. **Fix frontend `ProgressPage` missing CSS class** — `frontend/src/pages/ProgressPage.jsx:162`. Uses `section-heading` but only `page-title` is defined in `styles.css`.

8. **Add nginx security headers** — `frontend/nginx.conf`. Missing: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`.

---

## 5. Low / Info — Nice to Have

- Remove dead deps: `react-leaflet` (package.json), `numpy`, `alembic` (requirements.txt)
- Run backend container as non-root (`backend/Dockerfile` has no `USER`)
- Normalise `power_curve` JSON keys — stored as `int`, read back as `str` from Postgres; coerce with `{int(k): v for k, v in curve.items()}`
- `publication.updated_at` never updated on PATCH — add `onupdate=lambda: datetime.now(timezone.utc)`
- The `--profile frontend` flag in startup docs is a no-op (no `profiles:` key in compose)
- Add backend `healthcheck:` block in docker-compose.yml
- Remove the `.clear()` on successful login in brute-force throttle (`api/auth.py:44`)
- `CHUNK_SIZE = 50` in `brouter.py:25` — defined, never used

---

## 6. Points of Contention

**CORS wildcard severity** — Security rated Medium; Backend argued Low (`allow_credentials=False` limits exposure to public-by-design endpoints). **Ruling:** Low-Medium; fix during nginx hardening pass, not urgent standalone work.

**POSTGRES_PASSWORD severity** — DevOps rated High; Security countered that exploiting it requires first compromising BRouter (no known RCE surface), making it Medium. **Ruling:** Medium; network isolation is genuine mitigation, but the default must not persist.

**`--reload` framing** — DevOps flagged as reliability issue; Security added a DoS angle (filesystem writes trigger restarts); Backend noted it must be removed *before* the `run_in_executor` async fix to avoid `ProcessPoolExecutor` conflicts. **Ruling:** High priority; sequencing constraint (remove `--reload` first) is the key operational fact.

**Session-derived `avg_speed_kmh` severity** — Data rated Medium; Backend argued High-Medium given downstream effects on personal bests and peer comparison. **Ruling:** Medium-High; fix in `_derive_summary_from_points` with a backfill script for existing rides.

---

## 7. Underexplored Areas

**No re-ingest path for existing bad rides.** Several findings (BRouter ordering, unreliable session fields) have already affected rides in the database. The raw FIT files are preserved on disk, but there is no documented re-ingest path that would update existing rows without creating duplicates. A "re-enrich in place" backfill script would let the owner repair current data.

**`road_class` is entirely unused in analytics.** ~43% of track points are `track` or `path` (forest/agricultural roads). The data exists today; a simple "forest riding %" stat per ride would be a high-value analytics addition with minimal engineering.

**No reviewer audited the iOS Shortcut upload flow end-to-end.** `iOS_SHORTCUT.md` reportedly omits the `Authorization` header from the example; no reviewer verified the full round-trip through NPM's proxy layer.

**Image content validated by extension only.** `python-magic` or `imghdr` magic-byte validation is absent; `X-Content-Type-Options: nosniff` is a browser-side mitigation for a server-side gap.

**`get_power_trend` has no caching.** The triple nested loop (weeks × rides × durations) runs on every dashboard load. At current ride count it is invisible; at 300+ rides it will become the slowest public endpoint.
