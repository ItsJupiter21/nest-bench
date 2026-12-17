# nest-bench

Nest parts on sheets, in the browser. Open DXF, SVG, STEP, STL, OBJ or 3MF files, set up the sheet, nest them with
[nest-pack](https://github.com/ItsJupiter21/nest-pack), and download the layout for your laser, router or printer.

**Try it:** https://nest.spunwave.com (beta: https://beta.nest.spunwave.com)

Your files and jobs never leave your browser; the site only counts visits anonymously
([Privacy](https://spunwave.com/privacy/)).

## Features

- Imports DXF, SVG, STEP, STL, OBJ and 3MF (including Bambu Studio and OrcaSlicer projects), in mm or inches.
- Groups parts by material and thickness, each nested on its own sheets.
- Sheet setup per job type: size, margin, part gap, grain, parts in holes, kerf compensation and common-line cutting.
- A library of part-used sheets, and workholding (clamps, screws) as no-go zones.
- Downloads DXF, STEP, 3MF plates and JSON.
- Opens jobs straight from the Nest feature in Onshape, and copies the layout back.
- Jobs are saved in the browser; backups and team defaults are single files to download and share.

## Demos

Open one under "Or try a demo" on an empty job, or by address, such as https://nest.spunwave.com/#arm:
`#cnc`, `#laser`, `#print`, `#arm`, `#plates171`, `#laserbed`, `#texas`.

## Development

```
npm install
npm run serve          # http://localhost:8417/, rebuilt on every change
npm test               # unit tests (Node)
npm run test:browser   # the page in headless Chromium
npm run test:firefox   # the page in headless Firefox
npm run test:step      # STEP in headless Chromium
npm run typecheck
npm run build          # the site, in dist/
```

A push to `main` deploys https://nest.spunwave.com; a push to `beta` deploys the beta. Both run the tests first
(more in [docs/DEPLOY.md](docs/DEPLOY.md)).

## Licence

MIT. Bundled third-party code (nest-pack, OpenCascade under the LGPL 2.1 with its exception, and others) is listed in
the `THIRD-PARTY.md` the build writes into `dist/`.
