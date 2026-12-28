# AGENTS.md

Context for AI coding agents (and humans) working on this repo.

## What this is

An internal tool that computes how to pack boxes of many different products (SKUs) into a shipping container, and shows the result in 3D. It is a **single static HTML file** (`index.html`) with no backend and no build step. It is hosted on GitHub Pages, and can also be opened directly from disk.

The user's workflow: export box dimensions from an Access database to CSV, load the CSV into the page, enter the container size and a tolerance, click Pack.

A separate **sales forecasting** component is planned (see "Future work"). It is not part of this repo yet.

## Repo layout

- `index.html`: the entire app (HTML, CSS, JS in one file).
- `AGENTS.md`: this file.

Keep it a single file unless there is a strong reason to split. Simplicity of hosting and of "double-click to run" is a feature.

## The problem being solved

Input:
- Container inner dimensions `{L, W, H}` (almost always the same container).
- About 100 SKUs, each with box dimensions (`l`, `w`, `h`) and a **target count**.
- A **tolerance** percentage (default 10%).

Output: a packing plan whose per-SKU counts stay within `target * (1 ± tolerance)`, maximizing packed volume. It is a heuristic, not an optimal solver (3D bin packing is NP-hard).

## Hard constraints (do not change without asking the user)

- **Volume-limited only.** Weight is intentionally ignored.
- **Upright by default.** 2 orientations per box: `l x w` or `w x l`, with height `h` unchanged. A square footprint has one. Only SKUs flagged `can_tip` (optional 6th CSV column, `yes`/`no`, blank = no) may be tipped onto a side, and only in the optional final phase 3, only on top of other boxes (`z > 0`), and only when the "Allow tipping" checkbox is on. Fragile SKUs must never be tipped, so the default is no.
- **Support rule.** A box not on the floor must have at least 90% of its underside resting on other boxes' tops.
- **Counts are bands, not exact.** Each SKU has `min = ceil(target*(1-tol))` and `max = floor(target*(1+tol))`.
- **No data leaves the browser.** Do not add network calls that send user data anywhere. The only external request is loading three.js from cdnjs.

## Coordinate system

Packer coordinates: `x` along container length (back to front), `y` across width, `z` up. A placed box is `{x, y, z, w, d, h, skuIndex}` where (x, y, z) is its minimum corner and `w, d, h` are its sizes along x, y, z.

three.js uses Y-up, so the viewer maps packer `(x, y, z)` to three.js `(x, z, y)`. This is done in `drawBoxes()`. Keep the mapping in that one place.

## Code map (all inside `index.html`)

The `<script>` is divided into numbered sections:

1. **Input parsing**: `parseCSV()`. Accepts comma, tab or semicolon separators, with an optional header row. Columns: `sku, length, width, height, target_count[, can_tip]`.
2. **The packer**: `pack()`, `validate()`, `SORT_ORDERS`.
3. **Running the packer**: `run()`, `startPack()`, `cancel()`, `workerSource()`. Runs each sort order in its own Web Worker, with a main-thread fallback.
4. **Results**: `showResult()`, `tableToCSV()`, `exportCSV()`.
5. **3D viewer**: `initViewer()`, `drawBoxes()`, `renderScene()` using three.js.
6. **Sample data and event wiring**: `loadSample()` (seeded pseudo-random, deterministic).

## How `pack()` works

Greedy first-fit with "candidate points":

1. Keep a sorted list of candidate corners, starting with `(0,0,0)`.
2. To place a box, walk the points in order and take the first `(point, orientation)` where `fits()` is true: inside the container, no overlap with any placed box, at least 90% supported.
3. After placing, remove candidate points inside the new box and add three new ones: right of it `(x+w, y, z)`, in front `(x, y+d, z)`, on top `(x, y, z+h)`.
4. Points are sorted by `x`, then `z`, then `y`. This fills the container like a wall from the back, floor upward, which is also easy to load.
5. **Phase 1** places every SKU up to its `min` count, SKUs ordered by the current comparator. **Phase 2** repeatedly places one more unit of the SKU with the lowest `placed/target` ratio until all SKUs are at `max` or cannot fit. **Phase 3** (only with tipping allowed) repeatedly tips one more unit of a `can_tip` SKU into leftover headroom: SKUs below their minimum first, then lowest `placed/target`. Tipped boxes get the usual overlap and 90% support checks and are marked `tipped: true`.
6. A SKU is marked `dead` the first time one of its units fails to fit. This is valid because free space only shrinks.
7. Score = packed volume minus 3x the volume of any units missing from a SKU's minimum. The best of the 4 sort orders wins.

Results look like `{boxes, states, volume, score, tipped, check}`. `states` holds per-SKU `{sku, l, w, h, target, index, min, max, placed, dead, orientations}`.

## Invariants and gotchas

- **Worker serialization.** `pack`, `validate` and `SORT_ORDERS` are copied into Web Workers using `Function.prototype.toString()` (see `workerSource()`). Therefore **inside those functions, reference only `EPS` and each other.** Do not use `$()`, `document`, `container` (the global), `current`, or any other page variable. A new helper used by `pack()` must either be defined inside `pack()` or be added to `workerSource()` as well.
- **Worker messages.** Workers must send only structured-cloneable data (no functions, DOM nodes). Any new option that `pack()` needs (like `allowTip`) must be added to the `postMessage` in `startPack()`, the destructuring in `workerSource()`, and the main-thread fallback call.
- **Floating point.** All geometric comparisons use `EPS` (`1e-4`). Keep using it.
- **Performance.** `fits()` scans every placed box, so cost grows roughly quadratically with box count. It is the hot loop. Keep it allocation-free (plain indexed `for` loops, no closures inside).
- **Sort order of points matters.** Changing the point sort changes the loading pattern and utilization. Treat that as a behavior change, not a refactor.
- **Validation covers overlap and bounds only.** The 90% support rule is enforced during placement, not re-checked by `validate()`. If you change placement logic, consider extending `validate()` to check support too.
- **Escape user text.** SKU names are inserted into HTML via `escapeHtml()`. Keep doing that.
- **three.js is pinned** to r128 from cdnjs, which has no `OrbitControls` in the core build, so orbit and zoom are hand-written. Pin exact versions of any new library, and avoid APIs newer than r128.
- **No browser storage assumptions.** The app does not persist anything. If adding persistence, wrap `localStorage` in try/catch.
- **`exportCSV()` has a host-specific branch.** If `window.claude` exists (the app was previewed inside Claude), it uses that download API; otherwise it uses a normal Blob download. The branch is harmless on GitHub Pages. Do not remove the fallback.

## Testing

There is no test framework. To check a change:

1. Open `index.html`, click **Load sample data**, and confirm: the stats show a plausible utilization (roughly 70-90% for the sample), the overlap/bounds check says `OK`, and the 3D view looks coherent (no floating or interpenetrating boxes; use the cut-away slider to look inside).
2. Load the user's real SKU CSV if available and compare utilization before and after the change.
3. For algorithm changes, a good habit is a small Node script that extracts `pack` and `validate` (they are pure functions of their inputs plus `EPS`), runs several random instances, and asserts `validate(...) === "OK"` and that every SKU's `placed` is within `[0, max]`.
4. Check that Cancel works and that the page stays responsive during a large pack.

## Conventions

- Plain JavaScript, no framework, no bundler, no TypeScript.
- Keep comments explaining *why*, especially in `pack()`.
- Keep the UI theme-aware: colors come from the CSS variables at the top of the file, with light and dark values.
- Preserve the CSV column order and the output CSV columns (`sku, target, min_allowed, max_allowed, packed, delta_vs_target_pct, status, tipped`) unless asked, since the user may have downstream spreadsheets.

## Known limitations

- Greedy: no backtracking, so an early placement can block a better arrangement.
- First-fit, not best-fit: with mixed box heights it can leave air gaps above short boxes.
- Only 4 deterministic strategies, no randomization or local search.
- No weight, stacking-strength, or fragility limits (by design for now).
- No export of the full placement list (box positions).
- Very large jobs (thousands of boxes) can take many seconds, even with workers.

## Ideas for future work (ask the user before starting)

- **Better placement:** evaluate all candidate points and choose the tightest fit (best-fit) instead of the first fit.
- **More search:** randomized SKU orderings across many workers, then keep the best; or a local-search pass that swaps or re-places boxes.
- **Block packing:** group identical boxes into rectangular blocks before placing, which improves loadability.
- **Speed:** a spatial index (grid or sorted intervals) for `fits()`.
- **Export:** a CSV of every placed box (`sku, x, y, z, w, d, h`), and a layer-by-layer loading sheet.
- **Weight limits:** add per-SKU weight and a container max, as an extra feasibility constraint.

## Planned: sales forecasting integration

The user wants to forecast sales from historical data (currently in an Access database, about 5 GB, which will be exported to SQLite/Parquet) and feed the forecast into the packer as the **target counts**. Keep the packer decoupled from it:

- The packer's contract is: container dimensions, plus a list of `{sku, l, w, h, target}`, in; a packing plan out. It does not know where targets come from.
- The forecast will likely need real compute (Python) and so a small backend or an offline script that emits a CSV in the same format the packer already reads. The simplest integration is: forecast job writes `sku,length,width,height,target_count` CSV, user loads it into the page. Prefer that over coupling the two codebases.
- Do not add a backend to this repo without discussing it with the user, since the static, no-install nature is a deliberate choice.
