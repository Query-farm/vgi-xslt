<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Run XSLT 3.0, XQuery 3.1 & XPath 3.1 over XML in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-xslt/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-xslt/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-xslt/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-xslt?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/xslt/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-xslt</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **XSLT 3.0 / XQuery 3.1 /
XPath 3.1** into DuckDB/SQL. Transform, query, and **shred** XML documents from
plain SQL — extract values, evaluate XPath, run XQuery FLWORs, and explode one
document into many rows — backed by [SaxonC-HE](https://www.saxonica.com/) via
the [`saxonche`](https://pypi.org/project/saxonche/) Python bindings.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/xslt/">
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

ATTACH 'xslt' AS xslt (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-xslt@v0.5.0 vgi-xslt-worker'
);

-- Pull the string value of an XPath match out of a document.
SELECT xslt.main.xpath_string('<r><a>x</a></r>', '//a');

-- Test an XPath count predicate as a boolean.
SELECT xslt.main.xpath_boolean('<r><a/></r>', 'count(//a) = 1');

-- Read a numeric value out of a document via XPath.
SELECT xslt.main.xpath_number('<r><n>42</n></r>', 'number(//n)');
```

## Documentation

- **[Orchard: Run XSLT 3.0, XQuery 3.1 & XPath 3.1 over XML](https://query.farm/products/orchard/connectors/xslt/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/xslt/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
