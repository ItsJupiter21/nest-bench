# nest-bench

Nest parts on sheets, in the browser. Open DXF, SVG, STEP, STL, OBJ or 3MF files, set up the sheet, nest them with
[nest-pack](https://github.com/ItsJupiter21/nest-pack), and download the result as DXF, STEP, 3MF or JSON.

- **The site:** https://nest.spunwave.com (built from `main`)
- **The beta:** https://beta.nest.spunwave.com (built from `beta`)

Your files and jobs never leave your browser. The site only counts visits anonymously
([Privacy](https://spunwave.com/privacy/)).

## Using it

### Parts

- Drop or open files, or a zip of them. Units come from the file: DXF `$INSUNITS`, SVG sizes, 3MF units. When a file
  doesn't say, its review asks. STL and OBJ are read as mm.
- Each file gets a review: a preview, its layers, units, joins and repairs (for a STEP, its bodies).
- The same part drawn several times becomes one part with copies.
- In the part list, per part: copies, which side faces up and whether it may be turned over, its rotation ("any way",
  "with the grain" or "as drawn"), or leave it out. Parts too big for the sheet are marked red.
- **Groups:** parts are grouped by material and thickness, and each group is nested on sheets of its own. A group's
  heading sets its parts' material and thickness; a part's own Material field moves it to another group.
- **Material:** the file's (a 3MF's filament), else guessed from the part's name ("Plate, Alu, Gearbox" is
  Aluminium). STEP files from Onshape carry no material. A STEP plate's thickness is its own; a thickness can be
  typed in mm or inches (`6.35`, `1/4"`, `0.25 in`).

### Sheet

- **Job types:** Laser cut, CNC, Printed, and your own. Each keeps the sheet setup for its jobs: size, margin, part
  gap, grain, kerf and so on. A job's type is guessed from its first file; a slicer 3MF's bed sets the sheet.
- **Sheet options:** size, margin, gap (all in mm), parts in holes, the grain's direction, and whether each material
  and thickness gets its own sheets.
- **Sheet library:** sheets saved "as cut" after a nest, with their used part as a no-go zone. A job can start on any
  of them, each with the parts of its material and thickness.
- **Workholding:** clamps, screws and fixtures, kept for any material: no-go zones on every sheet. Draw them in a DXF
  or SVG (a shape on a layer named "sheet" sets the corner), or type them in. A job type can start its jobs with some.
- **Kerf** (for cutting): the width of the cut. With "Compensate for kerf" ticked (by the DXF button), the DXF's
  outlines are offset half the kerf outward and its holes half the kerf inward, so a laser's parts come out true.
  Untick it when the CAM compensates itself. The box only shows when the kerf is above 0.
- **Common-line cutting** (for cutting): two parts' straight edges are lined up a kerf apart so that one cut does
  both. The DXF draws each shared cut once, on a layer of its own (`COMMON`).

### Nesting and downloads

- Nest runs until you press Stop, trying better layouts as it goes. "Watch it work" shows each try.
- **Downloads:** DXF; STEP (the plates on their sheets, as an assembly); 3MF plates (back into the 3MF they came
  from); the job JSON (a nest-layout export) and the layout JSON.

### Onshape

The Nest feature's Link in Onshape opens `https://nest.spunwave.com/#nest=<export>`. That makes a new job of its
parts and nests it at once. "Copy layout for Onshape" then copies the layout to paste into Nest's External tab. The
parts stay in the address's #hash, which browsers never send to a server, and the page clears it after reading.

### Saving and sharing

- **Saved jobs:** kept in the browser (IndexedDB). Browsers may clear their storage, so download a backup now and
  then: one zip of all jobs, libraries and job types, to open again later.
- **Team defaults:** one JSON file with the Sheet tab's setup, to share with a team: the job types, the sheet library
  and the workholding, but no jobs. In Saved jobs: "Download team defaults" and "Open team defaults…". Opening it
  replaces what has the same name.
- **On the beta:** "Copy everything from nest.spunwave.com" copies the main site's jobs, libraries and job types into
  the beta, inside the browser.

### Demos

On an empty job, under "Or try a demo", or by address. A demo adds its machine (a job type), workholding and library
sheets, all marked "(demo)", and shows notes on what to look at.

| Address | Demo | Files |
|---|---|---|
| `#cnc` | Team 6995's robot plates on a 24 × 12 in router, with toe clamps and a part-used aluminium sheet | STEP |
| `#laser` | Plywood parts on a laser, with grain | DXF, SVG |
| `#print` | A slicer project with two filaments | 3MF |
| `#arm` | Arm plates of team 4303's 2024 CADathon robot (19) | Nest export |
| `#plates171` | 171 plates from FRC teams' public CAD, the first sheet already partly cut | Nest export |
| `#laserbed` | The same plates twice (342), on a 3 × 1.5 m laser bed | Nest export |
| `#texas` | How many Rhode Islands fit in Texas | Nest export |

The original site's addresses still work: `#demo` (the arm plates), `#plates160` and `#6995`. The files are in
`public/demos/`; `test/make-demo-3mf.mjs` writes the 3MF.

## The code

| Where | What |
|---|---|
| `src/import/` | The importers. DXF and SVG are read exactly: arcs stay arcs, Béziers become B-splines, ellipses rational splines. Pieces are joined into loops (ends within 5 µm by default), loops into parts with holes. |
| `src/import/mesh.ts` | STL, OBJ and 3MF (with Bambu Studio and OrcaSlicer plates). Each body is laid flat by Nest's rules; outlines are polygons. |
| `src/import/step/` | STEP, read as Onshape's Sheet layout reads it: Nest's rules over OpenCascade built to WebAssembly, in a worker loaded only for a STEP. See `docs/STEP.md`. |
| `src/export/threemf.ts` | A nest written back into its 3MF, a build plate per sheet. (STEP out is written by the STEP worker.) |
| `src/job.ts` | A job: its files, their review choices, edits to parts, the sheet; and the nest-layout export made from it. |
| `src/groups.ts` | Each material and thickness nested on its own sheets. |
| `src/defaults.ts` | Job types. |
| `src/demos.ts` | The demos. |
| `src/offcut.ts` | The sheet library: a sheet saved "as cut" keeps a rough outline of its used part (a staircase in bands a 40th of its short side) as one no-go zone. |
| `src/store.ts`, `src/backup.ts` | Saved jobs (each file kept once, by its SHA-256), the backup zip and team defaults. |
| `src/bridge.ts` | The main site's side of the beta's copy. |
| `public/index.html`, `src/main.ts` | The page. |

`npm run build` bundles the page with esbuild into `dist/`. nest-pack's worker is an entry of its own, its engine a
chunk only that worker loads; the STEP worker and its OpenCascade module (`public/occt/`, built by the scripts in
`occt/`) load only for a STEP. nest-pack is a dependency pinned to a tag, used only through its stable API (its
`API.md`).

```
npm install
npm test               # in Node: the importers, the job, the used part, STEP in and out
npm run test:browser   # headless Chromium: import, nest, save as cut, the demos, Onshape's link; copy to the beta
npm run test:firefox   # headless Firefox: a 3MF, saved jobs, a backup and team defaults out and in, a STEP
npm run test:step      # headless Chromium: a STEP read, nested and written back
npm run typecheck
npm run serve          # http://localhost:8417/, rebuilt on every change
npm run build          # dist/: the site (see Deploys)
```

## Deploys

- A push to `main` or `beta` deploys it. `.github/workflows/deploy.yml` runs the typecheck and tests, builds `dist/`,
  and pushes it as the one-commit branch `site-main` or `site-beta` (never push those by hand). A build whose tests
  fail is not published.
- The spunwave server checks those branches every minute and switches to a new build at once, so a push is live
  within about two minutes. `/SOURCE_COMMIT` on each site gives the commit it was built from.
- The beta is kept out of search engines.
- **Rollback:** revert the commit and push. Or, on the server, `nest-pull rollback main` (or `beta`) serves the build
  before it until the next push; `nest-pull list` shows the last five builds.
- `.github/workflows/pages.yml` still publishes `main` on GitHub Pages too (https://itsjupiter21.github.io/nest-bench/).

## Licences

nest-bench is MIT. What it bundles (nest-pack and its engine, OpenCascade under the LGPL 2.1 with its exception, and
the rest) is listed in the `THIRD-PARTY.md` that the build writes into `dist/`.
