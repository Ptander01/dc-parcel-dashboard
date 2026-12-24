# DC Parcel Dashboard — Data Recovery / Rebuild Status

**Last updated:** 2026-09-28
**Status:** ⏸️ Paused (tabled by owner — resume later)
**Deployed:** https://dc-parcel-dashboard.vercel.app (currently broken — see below)
**Repo:** https://github.com/Ptander01/dc-parcel-dashboard
**Local clones:** `~/repos/dcp` and `~/repos/dcp-full` (identical; both track the same remote)

---

## TL;DR

The live dashboard shows **"Failed to load data: Failed to fetch data."** The two critical
data files (`sites.json`, `parcels.geojson`) were hosted on an **ephemeral Manus CloudFront
CDN** (`d2xsxph8kpxj0f.cloudfront.net`) that has since expired. They were **never committed to
git** and do **not** exist anywhere locally. The 562-parcel geometry layer is **permanently
unrecoverable** from surviving materials. A rebuild is possible but must be **site-level**, not
parcel-level, and requires ~12 more sites' detail that only a fresh screen-capture can supply.

---

## Root cause (confirmed with evidence)

`client/src/hooks/useData.ts` (lines ~4–6) hardcodes two dead CDN URLs:

```
SITES_URL   = https://d2xsxph8kpxj0f.cloudfront.net/310519663348511113/HQS4SQ7gKiCdBgjmaVCmNU/sites_89eb3daf.json
PARCELS_URL = https://d2xsxph8kpxj0f.cloudfront.net/310519663348511113/HQS4SQ7gKiCdBgjmaVCmNU/parcels_654f57cb.geojson
```

`Dashboard.tsx` hard-throws when either fetch fails:
```
if (error || !sitesData || !parcelsData) { /* renders "Failed to load data" */ }
```
And `useData.ts` throws `"Failed to fetch data"` when `!sitesRes.ok || !parcelsRes.ok`.

`usePhases.ts` (~line 76) also fetches `phases_7049f8fd.json` from the same dead CDN.

The other four data files load fine because they are **bundled locally** under
`client/public/data/`:
- `timeline.json` ✅
- `phase_assignments.json` ✅
- `phase_polygons.geojson` ✅
- `land_intel.json` ✅

> Note: the dashboard **did** work at deploy time. The CDN died later. Both facts are true —
> this is not a "wrong repo" or a bad build.

---

## What survives locally (all real — usable for a rebuild)

| Asset | Source | Coverage |
|---|---|---|
| Global metrics | screenshots | 562 parcels · 48,671 ac · $5,392,140,172 land value · $110,787/ac · 6 companies · 29 sites |
| Site names + parcelCount + acres + **land value** + `metaClusterName` grouping | screenshots | **~17 of 29 sites** (OpenAI ×9, Anthropic/AWS ×4, Google ×4) |
| Exact per-site land values | single-site screenshots | e.g. South Bend $4,365,200; Ridgeland $11,450 |
| Real **centroids** (decoded from Web-Mercator IDs) | `useData.ts` merge constants + `land_intel.json` keys | ~8 marquee sites (Fort Wayne, KC×3, Lueders×2, Mt Pleasant, Rainier IN, Colossus 2, Rainier MS×3) |
| Real **site-footprint polygons** (WGS84) | `client/public/data/phase_polygons.geojson` | marquee sites, tagged by Site + Phase |
| Real per-site/phase **aggregations** (parcelCount/acres/value) | `client/public/data/phase_assignments.json` | 5 sites: Google KC, AWS Indiana, Microsoft Mt Pleasant, XAI Colossus, Stargate Abilene |
| Timeline, land-intel | `client/public/data/*` | real, already loading |
| OSINT source | `osint-output/` CSVs + notes | entity resolution, land acquisition, capacity, methodology |

Screenshots used for reconstruction live in:
`~/Downloads/DC PArcel Dashboard Screenshots/` (23 PNGs, captured from the original screen recording).

## What is gone (unrecoverable from surviving materials)

1. **The 562 individual parcel polygons** — APN / owner / assessed values + geometry.
   Never in git, gone from the CDN, not derivable from screenshots (no coordinates in images).
   This is the data the **KPI cards, the data table, and the colored map parcels** are computed from.
2. **Per-site detail for ~12 sites** the original video never expanded:
   **Musk/Elon (5), Core42/G42 (2), Other (3), and the last 2 OpenAI sites.**
   Group totals are known; individual names/values are not.

---

## Architecture constraint (why a full faithful rebuild is impossible)

In `Dashboard.tsx` the KPIs, the bottom table, the map parcel polygons, and the symbology are
**all derived from parcel features** (`visibleParcels`), NOT from `site.metrics` or
`globalMetrics`. So an empty `parcels.geojson` leaves the app loading but hollow (0 ac, $0,
empty table). Site **markers** (from `site.dcPoint`) and **phase-boundary polygons** (from the
local `phase_polygons.geojson`) render independently and would still work.

---

## Fix options (decision pending)

### Option A — Honest site-level rebuild *(recommended)*
- Reconstruct `sites.json` from real data; bundle it locally under `client/public/data/`.
- Repoint `useData.ts` `SITES_URL` → `/data/sites.json`; make parcels **optional**; remove the
  hard-throw so a missing parcels file no longer crashes the app.
- Repoint `usePhases.ts` CDN URL → local (or make optional).
- **Drive KPIs + table from real `site.metrics`** instead of summing the lost 562 parcels.
  Requires edits to `Dashboard.tsx` (metrics `useMemo`), `KpiCards` (unchanged props), and
  swapping `ParcelTable` for a site-summary table.
- Map keeps real markers + real phase-footprint polygons + timeline/land-intel.
- **Retire the individual-parcel overlay** with a visible note that its CDN source expired.
- Every number shown traces to a real source. Survives interview scrutiny.
- **Blocker to completeness:** ~12 sites still thin unless a fresh capture is taken (below).

### Option B — Minimal "make it load"
- Just stop the crash: site markers + header metrics + timeline, no parcel/footprint table.
- Fast; thinner dashboard.

### Option C — Reframe as a case study
- Don't resurrect the live app. Present via the video + screenshots as a documented past build,
  since the live data source is dead.

---

## The one unlock that makes Option A *complete*

The only reason ~12 sites are thin is the original video never expanded those groups. A quick
second capture would close the gap: in the (now-dead) app UI, expand **Musk/Elon**,
**Core42/G42**, **Other**, and scroll **OpenAI** to its last 2 sites, and screenshot each
expanded list. **However:** the owner reports **no longer having access to the Manus project**,
so this capture may not be possible. If not, rebuild complete for the 17 known sites and mark the
remainder as group totals only.

---

## Concrete next steps when resuming

1. Decide Option A / B / C.
2. If A: write `client/public/data/sites.json` (schema = `SitesData` in `client/src/lib/types.ts`:
   `{ globalMetrics, sites: Site[] }`). Centroids: decode Mercator IDs
   (`lon = x/20037508.34*180`, `lat` via inverse Gudermannian) for known sites; approximate from
   known city/county for the rest.
3. Edit `useData.ts`: local `SITES_URL`, parcels optional, drop hard-throw.
4. Edit `usePhases.ts`: local/optional phases URL.
5. Edit `Dashboard.tsx`: compute `metrics` from `site.metrics`; guard `!parcelsData`.
6. Swap bottom `ParcelTable` → site-summary table; pass `[]` safely to `SiteIntelligencePanel`
   and `CompareSites` (verify they tolerate empty parcels).
7. `npx pnpm@9 install && npx pnpm@9 run check && npx pnpm@9 run build`; verify in browser
   (markers, phase-boundary toggle, KPIs, timeline). Redeploy to Vercel.

## Files of interest
- `client/src/hooks/useData.ts` — dead URLs + site-merge logic (merges are safe no-ops on a
  pre-merged 29-site `sites.json`).
- `client/src/hooks/usePhases.ts` — dead phases URL (~line 76).
- `client/src/pages/Dashboard.tsx` — parcel-driven KPIs/table; hard error gate.
- `client/src/components/ParcelMap.tsx` — markers from `dcPoint`, phase polys from local geojson.
- `client/src/lib/types.ts` — `Site`, `SiteMetrics`, `SitesData`, `ParcelProperties` schemas.
- `client/src/lib/companies.ts` — company grouping keys off `metaClusterName` first token.
