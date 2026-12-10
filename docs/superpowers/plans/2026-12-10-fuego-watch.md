# Fuego Watch Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One link opens God's Eye View in Spanish, framed on Volcán de Fuego, showing the villages and mudflow ravines at risk, recent activity, the wind at summit height, and the official sources. A 3 June 2018 replay is one click away.

**Architecture:**
- **One new folder.** A self-contained `src/fuego/` module holds small, tested parts:
  - geography
  - summit wind
  - activity summary
  - official links
  - the link builder
  - a plain-DOM side panel
- **Startup.** It starts from `src/app/tools.js` only when the page URL carries `fuego=1`.
- **Drawing.** Ravines and villages are drawn through GEV's annotation engine as feature-owned marks (`owner: 'fuego-watch'`), so the 3D renderer is untouched.
- **Data.** The geography is generated once by a script, from OpenStreetMap and the bundled Wikidata place tiles, into `public/fuego/*.json`, and is committed.

**Tech Stack:**
- Vite and Cesium (GEV), plain ES modules
- `node:test` with happy-dom for panel tests
- Puppeteer for the browser gate
- Open-Meteo, USGS FDSN, and GEV's `/api/firms` proxy

**Spec:** `docs/superpowers/specs/2026-12-10-fuego-watch-design.md`

## Global Constraints

### Environment and code
- **Node:** 24 (`nvm use 24`). npm 11 skipped install scripts: puppeteer uses system Chrome via `chromeExecutablePath()` in `scripts/qa-chrome.mjs`.
- **Running unit tests:** a single file runs with `node --import=./build/registerVue.js --import=./src/testSupport/loadCatalogs.mjs --test <file>`; the full suite is `npm test`. `src/render/cesium/gpuIcons.test.mjs` is timing-flaky and unrelated.
- **Translations:**
  - Every new user-facing string goes through `msg()`/`t()` from `src/i18n/index.js`. The source string is English.
  - The string must be added to **all** locale catalogs in `src/i18n/locales/` (ar, de, es, fr, he, it, ja, pt, ru, sv, uk, zh-CN). Then regenerate zh-Hant with `npm run i18n -- --zh-hant`. The catalog tests fail otherwise.
  - Spanish must be natural Guatemalan usage: *barranca*, *aldea*, *caserío*.
- **Keys:** no new API keys. FIRMS needs the existing `FIRMS_MAP_KEY` on the server; without it, hotspots read as unavailable.

### Disclaimer and missing data
- **Disclaimer copy** (exact, in Spanish), shown on the panel at all times, not dismissible: `No es una alerta oficial — siga a CONRED y al INSIVUMEH.` The English source string is `Not an official warning — follow CONRED and INSIVUMEH.`
- **Missing data:** a feed that failed, timed out or lacks a key renders `Sin datos: la fuente no responde` (en: `No data: the source is not responding`). Hotspots without a FIRMS key render `Sin datos: falta la clave de NASA FIRMS` (en: `No data: NASA FIRMS key missing`). Never `0` and never "no activity".

### Values
- **Summit:** Fuego `{ lat: 14.4748, lon: -90.8806, elevationM: 3763 }`; Acatenango `{ lat: 14.5011, lon: -90.8761, elevationM: 3976 }`.
- **Radii:**
  - communities within **15 km** of the summit
  - quakes within **30 km**, last **7 days**
  - hotspots within **10 km**, last **24 h**
  - a village "sits on" a ravine within **1.5 km**
  - downwind means a bearing within **±30°** of the ash heading and within **25 km**
- **Wind:** Open-Meteo `wind_speed_650hPa` / `wind_direction_650hPa` (650 hPa ≈ 3,600 m). Ash heads toward `(direction + 180) % 360`.
- **Ravine names:** use the spec's list exactly. Las Lajas, Ceniza, Seca, Taniluyá, El Jute and Santa Teresa are required. Honda, Trinidad, Mineral and Zarco are optional. Nothing else.

### Licensing and labels
- **Attribution:**
  - The ravines carry `© OpenStreetMap contributors, ODbL`.
  - The communities carry `Wikidata (CC0)`.
  - The volcano layer keeps the Smithsonian GVP non-commercial licence.
- **No invented geometry:** never invent ravine geometry. A ravine OSM doesn't have is reported as missing, not drawn.
- **Official sources** are always labelled `Fuente oficial` and link out; nothing is scraped in this version.

## Review Focus

1. **A feed answers but is empty.** The panel says the source answered, with zero events in the window (`0 sismos en 7 días (USGS M2.5+)`). It must not show the "not responding" wording. The sensitivity caveat must still be visible. *Tested in Task 4 and Task 6.*
2. **Open-Meteo answers with no value for the current hour** (a null in the hourly array). This reads as unavailable, not "0 km/h from north". *Tested in Task 3.*
3. **The page opens in English despite the link** (a stored language choice wins over `?lang=`). The Fuego link must still open in Spanish. Check `src/i18n/locale.js` order: `?lang=` comes first. *Tested in the Task 9 gate.*
4. **The person clears all marks** (Escape, or the clear key) and expects the ravines and villages to stay. Feature-owned marks are outside clear and undo. *Tested in Task 7.*
5. **The coordinator's slow connection.** One feed hangs, and the others still render with a 10 s per-feed timeout. *Tested in Task 6.*

---

### Task 1: Bring the labelled satellite map into the Fuego branch

**Files:**
- Modify (in `/Users/vpalma/gods-view/gods-eye-view`, branch `feat/esri-satellite-labels`): `scripts/qa-place-labels.mjs`, which may be half-edited
- Merge into: `/Users/vpalma/gods-view/fuego-watch` (`feat/fuego-watch`)

**Interfaces:**
- Produces: map stack id `esri-labels` in `VIEW_MAPS` (`src/view/index.js`) and in the share codec. It is the default when there is no Google key.

- [ ] **Step 1: Make the gate script parse.** Run `node --check scripts/qa-place-labels.mjs` in `gods-eye-view`. If it fails, finish the interrupted `chooseStack(page, id, {retries: 3})` helper: click the chip, then `waitForStack(page, id, timeoutMs)`, and retry on timeout. Also finish `waitForStack(page, id, timeoutMs = 15000)`. Expected: no output.
- [ ] **Step 2: Run the labels gate.** With the dev server up, run `node scripts/qa-place-labels.mjs --fixtures --url http://localhost:4173`. Expected: every check passes, then exit 0.
- [ ] **Step 3: Run the unit tests.** Run `npm test`. Expected: all pass except the known-flaky gpuIcons test.
- [ ] **Step 4: Commit on the labels branch.**
  ```bash
  git add -A && git commit -m "Add keyless Esri satellite + labels map stack and make it the default"
  ```
  Add the Co-Authored-By trailer.
- [ ] **Step 5: Merge into the Fuego branch.** In `/Users/vpalma/gods-view/fuego-watch`, run `git merge feat/esri-satellite-labels`, then `npm ci` if `node_modules` is absent, then `npm test`. Expected: a clean merge and tests pass.

---

### Task 2: Fuego geography and data builder

**Files:**
- Create:
  - `src/fuego/geography.js`
  - `src/fuego/buildData.js`
  - `scripts/fuego-build-data.mjs`
  - `public/fuego/ravines.json`
  - `public/fuego/communities.json`
- Test:
  - `src/fuego/geography.test.mjs`
  - `src/fuego/buildData.test.mjs`

**Interfaces:**
- Consumes: `greatCircleKm(from, to)` and `initialBearingDeg(lat1, lon1, lat2, lon2)` from `src/geoDistance.js`. Wikidata place tile rows are `[name, lat, lon, population, countryCode, qid]`. Fuego sits in tile `src/data/local_data/wikidata_places/10_-95.json`.
- Produces:
  - `FUEGO_SUMMIT`, `ACATENANGO_SUMMIT`, `RAVINE_NAMES` (`{ id, name, required: boolean, pattern: RegExp }[]`), `COMMUNITY_RADIUS_KM = 15` and `RAVINE_PROXIMITY_KM = 1.5`
  - `distanceToLineKm(point, coords: [lon, lat][]) -> number`
  - `nearestRavine(point, ravines) -> { id, name, distanceKm } | null`, which returns null beyond 1.5 km
  - `simplifyLine(coords, maxPoints = 40) -> [lon, lat][]`, Douglas-Peucker, keeping endpoints
  - `buildRavines(overpassJson) -> { ravines: Ravine[], missing: string[] }`, where `Ravine = { id, name, coords: [lon, lat][] }` and ways of the same ravine are joined into one entry per id
  - `buildCommunities(rows, ravines) -> Community[]`, where `Community = { name, lat, lon, qid, population, distanceKm, ravine: { id, name } | null }`: Guatemala only, within 15 km, sorted by distance
  - Files: `public/fuego/ravines.json` = `{ generatedAt, attribution, ravines, missing }` and `public/fuego/communities.json` = `{ generatedAt, attribution, communities }`

- [ ] **Step 1: Write the failing tests.**
  - `distanceToLineKm` gives 0 for a point on the line, and about 1.11 km for a point 0.01° north of an east–west segment at 14.47° N (tolerance 0.02).
  - `nearestRavine` gives the closer of two ravines, and `null` at 1.6 km.
  - `simplifyLine` on a 200-point line returns at most 40 points with the same first and last points.
  - `buildRavines`:
    - matches `Barranca Las Lajas` and `Río Las Lajas` to id `las-lajas`
    - ignores `Río Guacalate`
    - lists the absent required names in `missing`
  - `buildCommunities` on fixture rows `["Alotenango",14.4797,-90.8067,…,"GT","Q…"]`, `["Antigua Guatemala",14.5586,-90.7295,…]` and a Mexican row:
    - keeps Alotenango (about 8 km)
    - drops Antigua (about 18.8 km) and the Mexican row
    - sorts by `distanceKm`
- [ ] **Step 2: Run them and see them fail.** Run `node --import=./build/registerVue.js --import=./src/testSupport/loadCatalogs.mjs --test src/fuego/*.test.mjs`. Expected: FAIL, module not found.
- [ ] **Step 3: Implement `geography.js` and `buildData.js`.** Convert to an equirectangular frame at the point's latitude for segment distance (reuse `nearestOnSegment` from `src/geoDistance.js`).
- [ ] **Step 4: Run the tests and see them pass.** Same command. Expected: PASS.
- [ ] **Step 5: Write the build script.**
  - `scripts/fuego-build-data.mjs` POSTs to `https://overpass-api.de/api/interpreter`:
    ```
    [out:json][timeout:60];way["waterway"]["name"](14.30,-91.05,14.62,-90.70);out geom;
    ```
  - It reads the `10_-95` tile and writes both JSON files, pretty-printed, with `generatedAt` as an ISO date.
  - It prints `missing` and the community count.
  - Use a generic User-Agent `fuego-watch-data-builder`.
- [ ] **Step 6: Run the script.** Run `node scripts/fuego-build-data.mjs`. Expected: both files are written, at least 4 of the 6 required ravines are found, and there are at least 5 communities. If fewer, stop and report; do not hand-draw lines.
- [ ] **Step 7: Commit.**
  ```bash
  git add src/fuego scripts/fuego-build-data.mjs public/fuego
  git commit -m "Fuego Watch: ravine and community data from OSM and Wikidata"
  ```

---

### Task 3: Wind at summit height

**Files:**
- Create: `src/fuego/wind.js`
- Test: `src/fuego/wind.test.mjs`

**Interfaces:**
- Produces: `fetchSummitWind({ fetchImpl, signal, nowMs }) -> Promise<Wind>`, where `Wind` is one of:
  - `{ status: 'ok', speedKmh, fromDeg, towardDeg, time }`
  - `{ status: 'unavailable', reason: 'network' | 'no-value' }`
- Produces: `compassEs(deg) -> 'norte' | 'noreste' | … | 'noroeste'`, eight points.

- [ ] **Step 1: Write the failing tests.**
  - A stubbed `fetchImpl` returns hourly `time` and the two `650hPa` arrays. The hour nearest `nowMs` is chosen: `fromDeg: 90` gives `towardDeg: 270`.
  - A null at that hour gives `{status:'unavailable', reason:'no-value'}`.
  - A rejected fetch or a non-ok response gives `reason:'network'`.
  - `compassEs(270) === 'oeste'` and `compassEs(350) === 'norte'`.
  - The request URL contains `latitude=14.4748`, `longitude=-90.8806`, `hourly=wind_speed_650hPa,wind_direction_650hPa`, `timezone=UTC` and `forecast_days=1`.
- [ ] **Step 2: Run them and see them fail.** Same command, on this file. Expected: FAIL.
- [ ] **Step 3: Implement it.** Use `https://api.open-meteo.com/v1/forecast`. It never throws; abort errors propagate.
- [ ] **Step 4: Run the tests and see them pass.** Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "Fuego Watch: wind at summit height"`

---

### Task 4: Activity near the volcano

**Files:**
- Create: `src/fuego/activity.js`
- Test: `src/fuego/activity.test.mjs`

**Interfaces:**
- Consumes: `createFirmsSource({ fetchImpl })` from `src/layers/firms/source.js`. Its `getSnapshot()` returns `{ keyRequired: true }` or `{ fires: [{ lat, lon, acqDate, acqTime, frp, … }] }`. Also `acquisitionMsUtc(acqDate, acqTime)` from `src/data/firmsCsv.js`.
- Produces:
  - `fetchQuakes({ fetchImpl, signal, nowMs }) -> Promise<{ status: 'ok', count, strongest: number | null, latestMs: number | null } | { status: 'unavailable', reason: 'network' }>`, from `https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&latitude=14.4748&longitude=-90.8806&maxradiuskm=30&starttime=<ISO now-7d>&orderby=time`
  - `fetchHotspots({ fetchImpl, signal, nowMs }) -> Promise<{ status: 'ok', count, maxFrp: number | null } | { status: 'unavailable', reason: 'network' | 'no-key' }>`, which counts fires within 10 km of the summit in the last 24 h

- [ ] **Step 1: Write the failing tests.**
  - Quakes:
    - two features in range give `count: 2` and `strongest` equal to the larger `mag`
    - an empty `features` array gives `{status:'ok', count:0}` (Review Focus 1)
    - a fetch error gives `unavailable`
  - Hotspots:
    - fires at 3 km (now−2 h) and 20 km, plus one 30 h old, give `count: 1`
    - `{keyRequired:true}` gives `reason:'no-key'`
    - a thrown error gives `reason:'network'`
- [ ] **Step 2: Run them and see them fail.** Expected: FAIL.
- [ ] **Step 3: Implement it.** Neither function throws, except on abort.
- [ ] **Step 4: Run the tests and see them pass.** Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "Fuego Watch: quakes and hotspots near Fuego"`

---

### Task 5: The Fuego link and mode

**Files:**
- Create:
  - `src/fuego/link.js`
  - `src/fuego/official.js`
  - `scripts/fuego-link.mjs`
- Modify: `package.json` (`"fuego:link": "node scripts/fuego-link.mjs"`)
- Test: `src/fuego/link.test.mjs`

**Interfaces:**
- Consumes: `createView` and `viewToParams` from `src/view/index.js`, and `LIBRARY_SHARE_PARAM` (`'lib'`) from `src/library/selection.js`. The ledger tokens are `gvp-holocene-volcanoes` = `01` and `gdacs-disaster-alerts` = `0k`.
- Produces:
  - `FUEGO_QUERY_FLAG = 'fuego'`
  - `isFuegoMode(href: string) -> boolean`, true when the query has `fuego=1`
  - `fuegoWatchView()`: camera `{ lat: 14.40, lon: -90.88, altitude_m: 32000, heading_deg: 0, pitch_deg: -55 }`, layers `['earthquakes', 'local-firms', 'wind']`, map `'esri-labels'`
  - `fuegoWatchUrl(baseUrl) -> string`, which sets query `lang=es&fuego=1` and hash `viewToParams(fuegoWatchView())` plus `lib=01.0k`
  - `OFFICIAL_SOURCES`: `[{ id: 'insivumeh', name: 'INSIVUMEH', label: msg('Volcano bulletins'), url }, { id: 'conred', name: 'CONRED', label: msg('Alert levels and announcements'), url }]`

- [ ] **Step 1: Verify the official URLs.** Fetch the INSIVUMEH site and find the page that lists Fuego volcanic bulletins (*boletines vulcanológicos*). Also find CONRED's bulletin and alert page. Both must answer 200 and visibly carry Fuego bulletins or alerts. Record the URLs in `official.js` with the date checked in a comment. If either page can't be found, use the site's home page and note it in the commit message.
- [ ] **Step 2: Write the failing tests.**
  - `isFuegoMode('http://x/?fuego=1#lat=1')` is true; `'?fuego=0'` and no flag are false.
  - `fuegoWatchView().map === 'esri-labels'`, and the layers equal the list above.
  - Parsing `fuegoWatchUrl('http://localhost:4173/')` gives:
    - search params `lang=es` and `fuego=1`
    - hash `map=esri-labels` and `lib=01.0k`
    - `viewFromParams(hashParams).camera.lat === 14.4`
- [ ] **Step 3: Run them and see them fail.** Expected: FAIL.
- [ ] **Step 4: Implement it.** `scripts/fuego-link.mjs` prints `fuegoWatchUrl(process.argv[2] ?? 'http://localhost:4173/')`.
- [ ] **Step 5: Run the tests and see them pass.** Expected: PASS. Then run `npm run fuego:link`, which prints the URL.
- [ ] **Step 6: Commit.** `git commit -m "Fuego Watch: launch link and official sources"`

---

### Task 6: The Fuego Watch panel

**Files:**
- Create:
  - `src/fuego/panel.js`
  - `src/fuego/panel.css`
- Test: `src/fuego/panel.test.mjs`, using happy-dom (`@happy-dom/global-registrator`, as other DOM tests do)

**Interfaces:**
- Consumes:
  - Tasks 3–5 results
  - `Community[]` and the ravine data from Task 2
  - `t()` from `src/i18n/index.js`
- Produces: `mountFuegoPanel({ root, communities, sources, load, nowMs, onReplay }) -> { refresh(): Promise<void>, destroy(): void }`
  - `load` is `() => ({ wind: Promise<Wind>, quakes: Promise, hotspots: Promise })`.
  - Each promise is raced against a **10 s** timeout. A timeout renders as unavailable (Review Focus 5).
  - It refreshes every 10 minutes.
  - The root element is `<aside class="fuego-panel" data-fuego-panel lang="es">`.

**Panel sections**, in order, each with a `data-section` attribute:
1. `disclaimer`: the exact disclaimer copy, which is always present.
2. `activity`:
   - Quakes: `{count} sismos en 7 días (USGS M2.5+)`, plus the caveat `El INSIVUMEH registra la actividad volcánica menor que USGS no detecta.`
   - Hotspots: `{count} puntos de calor en 24 h (NASA FIRMS)`.
   - Unavailable feeds use the Global Constraints copy.
3. `ash`:
   - `Viento a 3,600 m: {speed} km/h hacia el {compass}`.
   - Below it, the downwind communities (Global Constraints rule) as `Comunidades en la dirección de la ceniza: …`, or `Ninguna comunidad del listado en esa dirección`.
   - Unavailable wind uses the Global Constraints copy, and the downwind list is not shown.
4. `communities`: one row per community: name, `{distance} km`, and `Barranca {name}` when it has one.
5. `official`: each source as a link (`target="_blank" rel="noopener"`), headed `Fuente oficial`.
6. `replay`: a button `Ver el 3 de junio de 2018` that calls `onReplay()`.

Every row's data time is shown (`Actualizado {HH:MM}`).

- [ ] **Step 1: Write the failing tests.**
  - With all feeds ok, every section renders and the disclaimer text matches exactly.
  - With quakes `{status:'ok', count:0}`, the text contains `0 sismos` and not `Sin datos` (Review Focus 1).
  - With hotspots `no-key`, the text shows the FIRMS-key copy and no digit count.
  - With wind never resolving and fake timers advanced 10 s, the ash section shows `Sin datos` and the activity section still renders (Review Focus 5).
  - Wind `towardDeg` toward Alotenango's bearing lists Alotenango as downwind.
  - `destroy()` removes the element and clears the interval.
- [ ] **Step 2: Run them and see them fail.** Expected: FAIL.
- [ ] **Step 3: Implement it.**
  - Plain DOM, with `textContent` only and no `innerHTML` from data.
  - Styles are scoped under `.fuego-panel`. It is fixed to the right, 320 px wide, and scrolls. It matches GEV's dark HUD: reuse CSS variables from `src/styles` if present. The disclaimer is in amber on top.
  - Add all English source strings and translations to every locale, then regenerate zh-Hant.
- [ ] **Step 4: Run the tests and see them pass.** Run the panel tests, then `npm test` for the catalogs. Expected: PASS.
- [ ] **Step 5: Commit.** `git commit -m "Fuego Watch: coordinator panel"`

---

### Task 7: Start Fuego Watch with the app and draw the map marks

**Files:**
- Create: `src/fuego/index.js`
- Modify: `src/app/tools.js`, right after `initAnnotations(...)` (about line 242)
- Test: `src/fuego/index.test.mjs`

**Interfaces:**
- Consumes:
  - `annotations.annotate(specs, { owner: 'fuego-watch', persist: true, flyTo: false })`, which returns `{ ids }`
  - `annotations.remove(id)`
  - `isFuegoMode` and `mountFuegoPanel`, and the fetchers from Tasks 3 and 4
- Produces: `startFuegoWatch({ annotations, root, fetchImpl, href, openStory }) -> Promise<() => void>`, which resolves to the stop function. A non-Fuego `href` is a no-op and resolves to a no-op.

**Marks:**
- each ravine: `{ type: 'route', points: coords → {latitude, longitude}, label: 'Barranca ' + name, color: 'red' }`
- each community: `{ type: 'pin', latitude, longitude, label: name, color: 'yellow' }`
- the summit: `{ type: 'pin', latitude, longitude, label: 'Volcán de Fuego', color: 'orange' }`

Use colours from `ANNOTATION_COLORS` in `src/annotations/annotationPalette.js`. If `orange` or `yellow` aren't there, pick the nearest listed ones. Owned marks are capped at 120, which is enough for 10 ravines, about 30 communities and the summit.

- [ ] **Step 1: Write the failing tests.**
  - With a stub `annotations`, given `href` with `fuego=1` and stubbed `fetchImpl` serving `/fuego/ravines.json` and `/fuego/communities.json`:
    - `annotate` is called once with `owner: 'fuego-watch'`
    - there is one route per ravine and one pin per community, plus the summit
    - the panel is mounted in `root`
  - The returned stop calls `remove` for each id and `destroy`s the panel.
  - Without `fuego=1`, `annotate` is never called.
  - If `ravines.json` fails, community pins are still drawn and the panel still mounts (Review Focus 4 covers the clear path through the owner semantics).
- [ ] **Step 2: Run them and see them fail.** Expected: FAIL.
- [ ] **Step 3: Implement it, and wire it in `tools.js`.**
  ```js
  const stopFuego = startFuegoWatch({
    annotations,
    root: document.body,
    href: location.href,
    openStory: (id) => {
      location.search = `?lang=es&fuego=1&story=${id}`;
    },
  });
  defer(() => stopFuego.then((stop) => stop()));
  ```
  - Use a dynamic `import('../fuego/index.js')` so non-Fuego pages don't load it.
  - If the browser-module-boundary test (`src/browserModuleBoundary.test.mjs`) complains, follow its rule.
- [ ] **Step 4: Run the tests and see them pass.** Run this file, then `npm test`. Expected: PASS.
- [ ] **Step 5: Check it in the running app.**
  - Open the URL from `npm run fuego:link`.
  - Expected:
    - Spanish UI
    - the labelled satellite map over Fuego
    - red ravine lines and yellow village pins
    - the panel on the right, with the disclaimer
  - Press Escape and the clear key: the ravines and pins stay (Review Focus 4).
- [ ] **Step 6: Commit.** `git commit -m "Fuego Watch: start with the app, draw ravines and communities"`

---

### Task 8: The 3 June 2018 replay

**Files:**
- Modify:
  - `src/scenes/recipes.js`: add a recipe to `PUBLIC_SCENE_RECIPES`
  - `src/stories/catalog.js`: add an entry to `SCENE_CONTEXT`
- Test: `src/fuego/story.test.mjs`

**Interfaces:**
- Consumes: the recipe shape of `flights-radar` (id, title, durationSec, style, ui, layers, cameraPath keyframes with `title`), and the Nepal scene's `SCENE_CONTEXT` shape (description, area, tMinMs/tMaxMs, moments, sources, background).
- Produces: recipe id `fuego-2018`, which the panel's `onReplay` opens via `?story=fuego-2018`.

**Recipe:**
- `title: msg('Fuego, 3 June 2018')`, `style: 'normal'`, `durationSec: 40`
- layers: `earthquakes` only
- 5 keyframes, each with a `title` (msg):
  1. `Volcán de Fuego and Acatenango` (summit, alt 30000, pitch −45)
  2. `The pyroclastic flow down Las Lajas` (14.43, −90.86, alt 12000)
  3. `San Miguel Los Lotes` (14.4194, −90.8458, alt 4000)
  4. `The Escuintla highway bridge` (14.4155, −90.8270, alt 4000)
  5. `Communities on the ravines today` (14.40, −90.88, alt 32000)

**Context:**
- `area { lat: 14.47, lon: -90.88, alt: 60000 }`, with `tMinMs`/`tMaxMs` set to 3 June 2018
- moments for keyframes 2 and 3
- `background`: `A replay of the 3 June 2018 eruption for training. Not an official hazard model. Figures: CONRED reported about 200 dead and missing.`
- `sources`: Smithsonian GVP Fuego page (`https://volcano.si.edu/volcano.cfm?vn=342090`) and CONRED

No imagery in this version; that is open item 3.

- [ ] **Step 1: Write the failing test.** `getSceneRecipeById('fuego-2018')` exists. It has 5 keyframes, all within 0.2° of the summit, and its context `background` contains `Not an official hazard model`.
- [ ] **Step 2: Run it and see it fail.** Expected: FAIL.
- [ ] **Step 3: Implement the recipe, context and translations.** Add the translations for all locales. If a pinned recipe-list test (scene recipe counts or ids) fails, update the pin with a comment, following the repo's pattern.
- [ ] **Step 4: Run the tests and see them pass.** Run this file, then `npm test`. Expected: PASS.
- [ ] **Step 5: Check it in the running app.** Click `Ver el 3 de junio de 2018` in the panel. The story plays its five shots in Spanish.
- [ ] **Step 6: Commit.** `git commit -m "Fuego Watch: 3 June 2018 replay story"`

---

### Task 9: Browser gate and docs

**Files:**
- Create: `scripts/qa-fuego-watch.mjs`
- Modify:
  - `package.json` (`"qa:fuego-watch"`)
  - `README.md` (the Fuego Watch note gains "How to open it")
  - `DATA_SOURCES.md` (rows for OSM ravines, Wikidata communities, the Open-Meteo 650 hPa wind and USGS FDSN near Fuego)

**Interfaces:**
- Consumes: `chromeExecutablePath()` from `scripts/qa-chrome.mjs`, and the `scripts/qa-place-labels.mjs` pattern (wait for `window.__godsEyeView` and `#loading-screen.hidden`).

The gate takes `--url` (default `http://localhost:4173/`) and opens `fuegoWatchUrl(url)`, with `localStorage` set to an English language choice first (Review Focus 3).

**Gate checks:**
1. `document.documentElement.lang` starts with `es`.
2. `window.__godsEyeView.mapStackController` reports `esri-labels`.
3. `[data-fuego-panel] [data-section="disclaimer"]` text equals the exact disclaimer.
4. Owned marks (`window.__gevAnnotations`) include the summit pin.
5. `--feeds-down` intercepts `api.open-meteo.com`, `earthquake.usgs.gov` and `/api/firms` and aborts them. Within 15 s the panel shows `Sin datos` in the activity and ash sections and no digit counts.
6. Clicking the replay button lands on a URL with `story=fuego-2018`, and the story player appears.
7. No page errors.

- [ ] **Step 1: Write the gate.** It exits non-zero on any failed check and prints each check's PASS/FAIL.
- [ ] **Step 2: Run it.** Run `npm run qa:fuego-watch` and `npm run qa:fuego-watch -- --feeds-down`. Expected: all PASS, exit 0.
- [ ] **Step 3: Update the docs.**
  - **README:** the `npm run fuego:link` instructions, and what the panel shows.
  - **Open items** still open: the pilot community, the 2018 imagery, and the bulletin feed. List them.
- [ ] **Step 4: Run the full suite.** Run `npm test`. Expected: PASS, apart from the known-flaky gpuIcons test.
- [ ] **Step 5: Commit and push.** Commit as `Fuego Watch: browser gate and docs`, then `git push`.

---

## After the build (not tasks)

- **Hardware test:** a manual run on a machine like the coordinator's.
- **Real-user walkthrough:** with the pilot community's coordinator.
- **Feedback** from both decides whether to build Approach B and what goes in the second version.
