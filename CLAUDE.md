# Working on this repo

Personal register app on top of the didUP Famiglia API. Plain Node 20, no
dependencies, no build step. Frontend is vanilla JS + Tailwind CDN in `public/`.

## Layout

- `argo.js` API client (OAuth2 PKCE login, token refresh, `apiRequest`)
- `server.js` HTTP server on port 3000, `/api/login`, `/api/data`, `/api/logout`,
  `/api/homework`, `/api/timetable`, `/api/attachment` (redirect to a notice board
  attachment), static files from `public/`, sessions in `data/sessions.json`
- `store.js` homework done flags and notes plus the weekly timetable, Supabase
  (`SUPABASE_URL` and `SUPABASE_SERVICE_KEY`) or `data/*.json` on the VPS; the
  tables and the `keepalive_ping()` function are in `supabase/schema.sql`
- `netlify/functions/keepalive.js` and `.github/workflows/keepalive.yml` ping
  Supabase daily so the free project does not pause
- `login-test.js` step by step login diagnostics
- `public/app.js` all the UI logic, `public/index.html` markup and Tailwind config
- `netlify/functions/api.js` the same API as `server.js` for Netlify, session in an
  encrypted cookie (needs `SESSION_SECRET`), config in `netlify.toml`

## Rules

- Never write credentials to disk. Only Argo tokens go in `data/`, which stays
  out of git together with `references/`.
- The UI is flat, on mobile and desktop alike: white page, thin `slate-200`
  outlines (`PANEL` and `LIST` in `public/app.js`), small radii, no shadows
  except `shadow-pop` on the dropdown and the dialogs. Color goes in text, dots
  and bars, not in backgrounds: the only fills are today (violet) and done (green).
  Desktop only changes go behind the `lg:` breakpoint.
- Every tab sets the page title and its summary line with `setHeader`.
- Averages are computed locally, see `computeAverages` in `public/app.js`. A grade
  counts unless `numMedia === 0` or `faMenoMedia === 'S'`. The average is the mean
  of the subject averages, there is no overall mean of every grade. Religion and
  civic education never count (`outOfAverage`).
- Periods filter by their dates (`inPeriod`), the `pkPeriodo` on grades does not
  match the one in `listaPeriodi`.
- The calendar only shows September to June of the current school year.
- Homework has no id from Argo: `homeworkKey` (due day, subject, text hash)
  is the key of the saved state. Changing its output orphans everything already saved.
- All code is in English: variables, functions, file names, endpoints, JSON keys,
  element ids, CSS classes, localStorage keys, database tables and columns, comments.
  Only the text shown in the UI is Italian. Argo's own field names (`desMateria`,
  `registro`...) stay as the API sends them, and get mapped to English objects
  right where they are read (`grades()`, `homework()` in `public/app.js`).
- Commit and push only when asked.
- `server.js` (VPS) and `netlify/functions/api.js` (Netlify) must keep the same
  endpoints and response shape, the frontend does not know which one it talks to.

## Commits

Conventional commits, in English, short and plain, for example
`fix(calendar): keep weekend days muted`. No AI trailers or co-author lines.
Avoid dashes and semicolons in the message, a colon after the scope is fine.

## Checking the UI

Run `node server.js` and open http://localhost:3000. For screenshots without a
real login use a mock server on another port and headless Chrome
(`--headless --screenshot --virtual-time-budget=3000`).
