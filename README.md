# nest-bench

Nesting in your browser: lay out flat parts on sheets for CNC, laser cutting or 3D printing.

**[Quick demo](https://nest.spunwave.com/#arm)** · [nest.spunwave.com](https://nest.spunwave.com) ·
[Nest FeatureScript for Onshape](https://cad.onshape.com/documents/c45956bd159c37926df1355b/w/b8cd47e74af2b458c63496aa/e/ccca6e0608827dc2613bed91)

nest-bench packs parts with [nest-pack](https://github.com/ItsJupiter21/nest-pack), an iterative nester based on
[sparrow](https://github.com/JeroenGar/sparrow): it keeps improving the layout until you stop it, or until it finds
nothing better for a minute. It runs entirely in your browser, so its speed is your computer's, and your files and
jobs never leave it (the site only counts visits anonymously: [Privacy](https://spunwave.com/privacy/)).

## Features

- **Import** DXF, SVG, STEP, STL, OBJ and 3MF: one part or a whole assembly at once, in mm or inches.
- **Groups:** parts are sorted by material and thickness (from the file, or the part's name), and each group gets
  its own sheets.
- **Parts in holes** to use the space inside other parts.
- **Laser cutting:** kerf compensation and common-line cutting.
- **Workholding:** mark where your clamps and screws are once, and every job keeps clear of them.
- **Partial sheets:** save a job's last sheet to the sheet library and use the offcut in a later job.
- **Export** DXF, STEP, 3MF and JSON, per sheet, per group or per job.
- **Save and share:** jobs are kept in your browser; team defaults put your team's setup in one file.

## Ways to use it

- **Onshape:** the [Nest FeatureScript](https://cad.onshape.com/documents/c45956bd159c37926df1355b/w/b8cd47e74af2b458c63496aa/e/ccca6e0608827dc2613bed91)
  nests a part studio's parts in Onshape, or sends them to nest-bench and takes the layout back. It is also in
  [FRCShaper](https://www.frcshaper.org/guides#guide/nest).
- **CAD → nest → CAM:** export STEP or DXF from your CAD, nest it here, and send the DXF or STEP to your CAM software
  or laser cutter.
- **3D printing:** drop a slicer's 3MF project and download it nested, with a plate per filament.
- **Your own app:** nest-pack has a stable API; FRCShaper and nest-bench both use it.

## Demos

[Arm plates](https://nest.spunwave.com/#arm) · [171 robot plates](https://nest.spunwave.com/#plates171) ·
[342 parts on a laser bed](https://nest.spunwave.com/#laserbed) · [6995's plates from a STEP](https://nest.spunwave.com/#cnc) ·
[Plywood on a laser](https://nest.spunwave.com/#laser) · [A 3D-print project](https://nest.spunwave.com/#print) ·
[How many Rhode Islands fit in Texas](https://nest.spunwave.com/#texas)

## Development

```
npm install
npm run serve   # http://localhost:8417/
npm test        # plus test:browser, test:firefox, test:step
```

A push to `main` deploys https://nest.spunwave.com and a push to `beta` deploys https://beta.nest.spunwave.com
([docs/DEPLOY.md](docs/DEPLOY.md)).

## Licence

MIT. Bundled third-party code (nest-pack, OpenCascade under the LGPL 2.1 with its exception, and others) is listed in
the `THIRD-PARTY.md` that the build writes into `dist/`.
