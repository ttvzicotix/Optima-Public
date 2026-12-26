# Project OPTIMA — Public Lab

> **Working codename.** **All Rights Reserved.** Public visibility does not grant permission to copy, modify, redistribute, or commercially reuse these materials without explicit permission.

This repository hosts the deliberately public, **synthetic-only** visual demonstration of **Project OPTIMA / LOCATE** — showing why changing the definition of *"best"* changes the optimal facility location.

The private `Optima-Core` repository holds the production HiGHS optimization engine. **No proprietary solver code, customer data, or credentials are published here.**

## Try the interactive visual PWA (no install needed)

Serve `demo/` locally (or open [`demo/index.html`](demo/index.html) directly) to explore and install **OPTIMA · LOCATE**:

- Interactive **SVG spatial map** comparing **p-median** (efficiency), **p-center** (fairness), and **maximal covering** (threshold coverage) on the exact same synthetic 3-district scenario.
- Highlights selected facility halo, distance/assignment lines, worst-served districts (`p-center`), dashed threshold radius, and uncovered demand (`maximal covering`).
- **Installable PWA** (`demo/manifest.webmanifest` + `demo/sw.js` + `demo/icon.svg`) — works offline from the pre-validated synthetic payload exported by `Optima-Core`.

## Learn more

- [`docs/HOW_LOCATE_WORKS.md`](docs/HOW_LOCATE_WORKS.md) — plain-language guide to all three location objectives.
- [`demo/README.md`](demo/README.md) — scope, provenance, and limitations of the synthetic demo.

## Licensing & Data

- **All Rights Reserved.**
- All coordinates, distances, and weights are **synthetic demonstration data** created solely to illustrate optimization trade-offs.
