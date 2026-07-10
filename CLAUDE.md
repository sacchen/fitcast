# CLAUDE.md — Fitcast (weather outfit recommender)

## What this is

A personal "what should I wear today" web app. It reads the day's hourly forecast and
recommends an outfit **from my actual wardrobe** — not abstract advice like "wear a light
layer," but "t-shirt, hoodie, and the thin jacket." The distinguishing feature vs. the many
existing apps is **whole-day trajectory reasoning**: it reasons over how the day changes and
tells me what to *start* in and what to *shed or add* later (e.g. "start in the sherpa, lose it
by early afternoon"), rather than mapping a single temperature to a single outfit.

Personal side project, not a product. Optimize for "finishable and useful to me," not for
scale, accounts, or generality.

## Scope for v1 (keep it small)

- **Three saved places: San Francisco, Davis, San Mateo** (coordinates table below), behind a
  quick place picker that defaults to the last-used place. A small "somewhere else" fallback
  resolves any city via Open-Meteo's free geocoding endpoint. No geolocation, no accounts.
  **Location rides on every label** — a Davis day gets Davis weather.
- **Single static HTML file, no backend.** See tech notes.
- Two pieces: **calibration** (daily labeling of real days, plus an optional seed deck) and a
  **today plan** for the selected place — conditions, the start outfit, and the shed/add times
  from the hourly series (trajectory engine v1). Everything else is v2+.

## Tech approach

- **Single HTML file, vanilla JS, client-side only.** No framework, no server needed for v1.
- **Weather data: Open-Meteo.** Free, no API key, no sign-up, **CORS-supported** (browser can
  call it directly — this is why no backend is needed). ~10k requests/day free for
  non-commercial use; attribution required (CC BY 4.0).
- Endpoint shape:
  ```
  https://api.open-meteo.com/v1/forecast
    ?latitude=37.7749&longitude=-122.4194
    &hourly=temperature_2m,apparent_temperature,precipitation_probability,windspeed_10m,weather_code,uv_index
    &timezone=auto&forecast_days=1
  ```
  Daily labeling passes `start_date=<date>&end_date=<date>` instead of `forecast_days` so
  yesterday can be back-labeled (the forecast endpoint serves the recent past too), and
  requests `temperature_unit=fahrenheit&windspeed_unit=mph` directly.
- **Geocoding (the rare "somewhere else" case):**
  `https://geocoding-api.open-meteo.com/v1/search?name=<query>&count=1` — same free /
  no-key / CORS deal as the forecast endpoint.
- **Use `apparent_temperature` (feels-like) as the working number, not raw `temperature_2m`.**
  It already folds in wind and humidity, removing most "it said coat but it was fine" error.
- `weather_code` (WMO codes) gives sunny / cloudy / **foggy** (45, 48). `windspeed_10m` flags
  windy. `uv_index` for sun. These matter a lot for SF (see SF notes).
- Deploy: drag the file onto Netlify / Vercel / GitHub Pages / Cloudflare Pages. Static, so it's
  live in minutes, free.

## Stack & conventions (don't over-tool this)

- **No framework, no build step.** One `index.html`: hand-written CSS in a `<style>` block,
  vanilla JS in a `<script>` block (ES modules fine). Do NOT reach for React / Vue / Vite /
  Next / Tailwind — this is a tiny personal tool and bloat is the thing to avoid.
- **Bun = dev server + package manager only, not a bundler.** Run `bunx serve .` (or a tiny
  `Bun.serve` static server) so it's served over `http://localhost` — `localStorage` and
  `fetch` behave more predictably over http than `file://`. Add a dependency only if genuinely
  needed (v1 shouldn't need any).
- **CSS hand-written and minimal.** No Tailwind for something this small; reconsider only if the
  UI grows. Semantic HTML, keep the JS light.
- **Python / uv is not used by the app.** Only acceptable for a throwaway helper script (e.g.
  generating the seed calibration deck) — not part of the shipped site.
- **Not a fit for the app:** static-site/content generators (Hugo, Pager-style tools). Those are
  for prose/blog sites. If I later write the project *up* as a blog post, that page is a content
  site and such tools fit there — but the app stays a hand-written `index.html`.

## Deployment (GitHub Pages, user site)

- Target: **`https://sacchen.github.io/fitcast/`** (own repo named `fitcast`, or a
  `/fitcast/` folder in the `sacchen.github.io` repo — same URL; prefer a separate repo).
  Linked from the projects index at `https://sacchen.github.io/projects/`.
- **Served from a SUBPATH, not root.** Use **relative paths** for any asset (`./script.js`, not
  `/script.js`) — a leading slash resolves to `sacchen.github.io/` and 404s. Keeping everything
  inline in one `index.html` avoids this entirely.
- **Shared-origin `localStorage` gotcha:** all projects on `sacchen.github.io` share ONE origin,
  so they share one `localStorage`. **Namespace every key with the project slug** (e.g.
  `fitcast:labels`, not `labels`) to avoid clobbering other projects.
- **Labels are localStorage-only and per-origin** — localhost and the Pages site have separate
  stores, and browsers may evict localStorage. The app has export (JSON to clipboard) / import
  (paste to replace) both for moving between origins and as the backup path for a dataset
  accumulated over months.
- HTTPS is fine: Pages is HTTPS-only and Open-Meteo serves HTTPS with permissive CORS — no
  mixed-content issue.
- Publish: push the repo, enable Pages in repo settings (branch root or `/docs`), done.

## My wardrobe (the items to recommend from)

Tops / layers (mids in increasing warmth):
- t-shirt — base, almost always on
- hoodie — main mid; hood also blocks wind on the head (partial shell)
- sherpa jacket — warmest mid
- thin wind/rain jacket — SHELL (blocks wind/rain, adds almost no warmth)

Bottoms:
- shorts
- thin athletic pants
- regular pants
- waterproof pants — rain overlay, worn *over* other pants

Extremities (Vans, gloves) are **deliberately not in the labeling config**: Vans is constant
(zero signal — a pre-checked chip that never changes teaches nothing), and gloves are a
cold+biking call that's easy to make manually and unlearnable until labels carry a biking
flag. Gloves return with the v2 biking toggle. The `extremity` role still exists in the
config schema for closets that need it.

(Sweater intentionally dropped from v1 to keep the model simple.)

### Seed outfit examples (for calibration)

- **Default / neutral day:** hoodie + shorts (or pants).
- **Davis, windy:** hoodie + shell. Wind, not rain, triggers the shell; hood + shell stack for
  wind.
- **Davis, cold + rainy, biking:** regular pants + waterproof pants + t-shirt + hoodie + sherpa
  + thin wind/rain jacket + Vans + gloves. The full-stack case — proves outfits are *stacks*,
  not single items.

### Preferences & observed patterns

- **Shorts over pants** — strong bias; I'll tolerate cool legs to stay in shorts, so the
  shorts→pants threshold sits low.
- **Hoodie is my go-out default.** I usually leave the house in it. I take it off when it's
  milder *indoors* — but that's an indoor decision the app can't see, so **the app only
  recommends for outdoor conditions** and shouldn't try to predict the indoor take-off. Let
  calibration set the actual outdoor thresholds rather than hardcoding when the hoodie comes on
  or off.
- **Top and bottom warmth look somewhat independent** — "hoodie + shorts" is a normal combo, so
  don't slave the pants choice to the same temperature that triggers the hoodie.

## The model: outfits are STACKS along independent axes

My wardrobe is a layering system, so the engine **builds a stack**, it doesn't pick one garment.
Axes:

1. **Insulation (stackable):** base (t-shirt) + zero or more mids, warmth order **hoodie <
   sherpa**. Cold days stack both (t-shirt + hoodie + sherpa). Driven by feels-like temperature.
   - The hoodie's hood also blocks wind on the head, so it can get favored slightly earlier on
     windy/foggy days than pure warmth math suggests — it lives on the insulation axis but
     nudges the wind axis.
2. **Shell (independent of temperature):** the thin wind/rain jacket. Added based on wind/rain,
   NOT on cold. This is why it appears in the Davis stack even though it isn't keeping me warm.
3. **Bottoms (a small ladder):** shorts → thin athletic → regular pants, by warmth. Waterproof
   pants are a rain *overlay*, not a rung. Strong shorts bias; decoupled from the insulation axis
   (see patterns above).
4. **Extremities / flags:** out of the labeling config for now (see wardrobe note) — Vans is
   constant, gloves wait for the biking toggle.

Rain and wind are **separate switches**, not warmth — they add the shell and/or waterproof
pants and never change the insulation math.

## The layering engine (whole-day reasoning)

For the window I'll be outside (v1 assume ~7am–10pm), from the hourly feels-like series:

- Find the **coldest** and **warmest** feels-like hours.
- **Base is set by the WARM end** — I can shed layers but can't add base, so the base has to be
  what I'm comfortable in at peak heat.
- **The layer I carry is set by the GAP** between the cold-end and warm-end stacks. Gap ≈ 0 →
  flat day, just the base. Bigger gap → carry a mid/jacket to add in the cold parts.
- **Shed/add timing** comes from scanning the hourly series for threshold crossings: first hour
  feels-like rises past the "base is enough" line → "lose the layer ~11am"; where it drops back
  in the evening → "back on ~6pm."

Then bolt on the switches: rain probability over threshold → add shell ("bring the thin
jacket"), upgrade to waterproof if already layering; strong wind → shell/windbreaker note; high
UV + clear → sunglasses/sunscreen note.

**v1 of this is built:** mids are recomputed per hour against the feels-like series over the
selected exposure spans, giving the start stack plus every "lose the hoodie ~11am" / "back on
~6pm" transition; the warm end capping the stack falls out of the per-hour math. Simplifications
that remain: the bottoms rung is fixed all day from the cold end (can't change pants midday —
revisit whether the shorts bias wants a warm-end rule instead), shell/rain are day-level
switches rather than per-hour, and the UV/sunscreen note isn't in yet.

## Calibration (how it learns MY thresholds) — daily-first

Labeling synthetic conditions turned out too abstract — there's no lived reference point for
"46°F foggy windy," and past weather isn't reliably remembered either. So calibration is an
**ongoing habit anchored to the day I'm actually living**, not a one-time deck:

1. **Daily labels (primary).** Each day the app fetches the day's actual conditions for the
   selected place from Open-Meteo, shows the day's shape ("foggy ~48° morning → sunny ~62°
   windy afternoon"), and asks **"what are you wearing today?"** — multi-select over the
   wardrobe (stacks, not single choices). Saved as a dated, real `(conditions → stack)` label.
   No memory required — I label the day I'm in. **Interaction budget ~3 seconds:** place
   defaults to last-used, tap items, save. Anything extra (back-dating to yesterday, the
   "somewhere else" city lookup) hides behind disclosure so the daily path never feels like a
   form. Three **"out during" span chips** (morning / afternoon / evening, all on by default)
   anchor the label at the coldest feels-like **while I was actually outside** — untick
   morning when I slept in. Anchoring at the whole-day minimum would poison the data ("no
   sherpa at 48°" on a morning I never felt); condition tags recompute over the same spans
   for the same reason. Default case stays zero extra taps. A day can hold **multiple labels
   for non-overlapping spans** — hoodie morning / no-hoodie afternoon is two labels straddling
   the shed threshold, the sharpest data point there is. Saving a label replaces any existing
   label it overlaps (an all-day save wipes a morning one and vice versa), and a labeled span
   can be deleted outright.
2. **Seed deck (optional bootstrap).** ~11 synthetic SF cards plus ~5 **Davis extreme anchors**
   (36–102°F) as a one-time rough start so thresholds are non-empty on day one. Each card
   carries a concrete scenario line ("cold wind off the water — Ocean Beach at dawn";
   "tule-fog January morning, biking to campus") to make it less abstract, and the UI marks
   the whole deck as a rough start. The Davis cards exist because real cold data can't arrive
   before winter and the engine otherwise extrapolates nonsense below SF's ~46° floor — they're
   guesses, but tied to remembered Davis days. Real days refine and should eventually displace
   all of it.
3. **One unified label shape:** `(place, date, spans, conditions, stack, source: seed|real)`. The app
   fetches conditions for THAT place and date, so a Davis day gets Davis weather and seed cards
   are just labels with synthetic conditions. Thresholds recompute from **all labels pooled
   across locations** — feels-like already normalizes climate, so pooling learns MY body, not a
   city. Recommendations still run per-place against whichever city is selected. Seed and real
   labels are weighted equally for now; the `source` tag exists so seed can be down-weighted
   later.
4. **Payoff / reason to open daily:** the today readout — current conditions plus the
   best-guess outfit from the learned thresholds. (Simple single-stack version for now; the
   whole-day shed/add trajectory is the next task.)

Derivation lives in ONE clearly separated, well-commented block, and the engine is
**user-agnostic**: thresholds and recommendations operate on `(config + labels)`, where the
wardrobe (item ids, roles: base / mid / shell / bottom / overlay / extremity, warmth ranks) and
preferences (e.g. the shorts bias, shell trigger ratio) are a DEFAULT CONFIG object. A different
person with a different closet is a config swap, not a code change — architectural cleanliness
only; still no accounts, backend, or database.

## SF-specific notes

- SF is mild and **wind/fog-driven**, so temperature alone barely separates days. A foggy windy
  58°F and a sunny still 58°F call for very different stacks. **For SF, sunny/windy/foggy carry
  MORE signal than the temperature swing** — the opposite of Davis. Make wind and sun-vs-fog
  first-class inputs in labeling, not afterthoughts.
- Davis, by contrast, swings hard (~30s winter mornings to 100+ summer afternoons), so its
  labels cover a much wider feels-like range than SF's mild ~45–70 band — pooling all
  locations' labels is what fills out the extremes.

## Later / v2+ (out of scope for v1)

- **Biking context toggle:** adds wind chill at speed, triggers gloves + waterproof pants.
- **Finer exposure hours:** the daily label already has coarse morning/afternoon/evening span
  chips; v2 could mark exact hours (e.g. 8am + 6pm commutes) so the cold points are those
  moments precisely — for recommendations as well as labels.
- Temperature-curve visualization for the day.
- Geolocation, saved locations, home-screen widget / morning notification (the glanceable
  morning use case wants one of these; hard for a website — note for later).
- Possibly reintroduce the sweater if the two-mid model feels too coarse.

## Coordinates reference

Preferred landmark-based coordinates for the three saved places (use these exact values):

| Location | Latitude | Longitude |
|----------|----------|-----------|
| San Francisco | 37.7749 | -122.4194 |
| Memorial Union, Davis | 38.5423045646685 | -121.74955669271425 |
| Hillsdale, San Mateo | 37.537694 | -122.300879 |

(SF uses a general city-center point; swap in a preferred SF landmark later if wanted.)
