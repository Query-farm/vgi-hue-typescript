<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-hue: Philips Hue lights in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-hue-typescript/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-hue-typescript/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-hue-typescript/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-hue-typescript?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/hue-typescript/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-hue-typescript</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm/vgi) worker, written in TypeScript, that lets DuckDB read and
control Philips Hue lights through a Hue bridge (CLIP v2 API). The live state of every
light, room, zone, scene and sensor is a table, and changing lights is a query.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/hue-typescript/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'hue' AS hue (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-hue-typescript'
);

-- Turn the kitchen's lights on at 40% and show what changed
UPDATE hue.main.lights SET is_on = true, brightness = 40
WHERE room = 'Kitchen' RETURNING name, brightness;

-- How many lights are on in each room
SELECT room, count(*) AS lights, count(*) FILTER (WHERE is_on) AS lit
FROM hue.main.lights
GROUP BY room
ORDER BY room;

-- Start the candle effect on every living-room light that has effects
UPDATE hue.main.lights SET effect = 'candle'
WHERE room = 'Living room' AND effect IS NOT NULL RETURNING name, effect;
```

## Documentation

- **[Orchard: vgi-hue: Philips Hue lights](https://query.farm/products/orchard/connectors/hue-typescript/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/hue-typescript/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (include a mock-bridge subprocess)
make test-sql                  # test/sql through DuckDB (stdio); TRANSPORT=launch|http
make lint-explain              # vgi-lint metadata check against the mock bridge
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
