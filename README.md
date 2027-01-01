# `sparql_parser` — W3C SPARQL 1.1 Query & Update Parser, Algebra & Formatter in Pure Blood

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/sparql-parser/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/sparql-parser/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/sparql-parser@v0.1.0 --name sparql_parser`
> **Docs & Benchmarks:** [blood-libs.github.io/sparql-parser/](https://blood-libs.github.io/sparql-parser/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.686 ms | 2.551 ms | **Blood 3.72× faster** |
| WASM32 `Oz` gz | 64.4 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 409.8 KiB / 2168 KiB | 684.7 KiB / 2432 KiB | -40% ELF |
| LLVM Tests | 26/26 passed (1.99s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

[![CI](https://github.com/Blood-Libs/sparql-parser/actions/workflows/ci.yml/badge.svg)](https://github.com/Blood-Libs/sparql-parser/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

`sparql_parser` (`github:Blood-Libs/sparql-parser`) is a complete, zero-dependency, pure **Blood `v0.0.26`** parser, SPARQL 1.1 algebra builder, and canonical SPARQL/SSE formatter for **W3C SPARQL 1.1 Query** and **W3C SPARQL 1.1 Update**.

- **Total purity:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (only Blood `std`), zero disk or network I/O.
- **Universal target support:** Compiles identically for Native LLVM (`x86_64`/`aarch64`), the Blood BIR VM (`--engine vm`), and freestanding `wasm32-unknown-unknown` with **0 host imports**.
- **Algebra parity with `spargebra 0.4.9`:** Produces matching `Query`, `Update`, `GraphPattern`, `Expression`, `PropertyPathExpression`, `AggregateExpression`, and `OrderExpression` algebra trees, including `new_join` BGP fusion, `Reverse`/`Sequence` property path desugaring, `LeftJoin` filter lifting, `GROUP BY`/`HAVING`/`SELECT`/`ORDER BY`/`Project`/`Distinct`/`Slice` layering, and RDF 1.1 `xsd:string` literal collapsing.
- **High-performance hand-written front end:** Direct `[u8]` streaming single-token-lookahead lexer with `const` 256-byte LUTs, length-dispatched zero-allocation ASCII case-insensitive keyword classifier, recursive-descent / Pratt expression parser, hybrid small-array (<=16 prefixes) / HashDoS-safe `std.SecureMap` prefix table, and strict recursion guard (`MAX_DEPTH = 128`).

## Installation

Add `sparql_parser` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep {
            name: "sparql_parser"
            source: .Git { url: "https://github.com/Blood-Libs/sparql-parser.git", tag: "v0.1.0" }
            caps: []
        }
    ]
    caps: []
}
```

## Quick Start

### Parsing & Formatting a SPARQL 1.1 Query

```blood
let query: sparql_parser.Query = sparql_parser.parse_query(
    "PREFIX wdt: <http://www.wikidata.org/prop/direct/> PREFIX wd: <http://www.wikidata.org/entity/> SELECT DISTINCT ?item ?label WHERE { ?item wdt:P31/wdt:P279* wd:Q5 . OPTIONAL { ?item <http://www.w3.org/2000/01/rdf-schema#label> ?label FILTER(LANG(?label) = \"en\") } } ORDER BY ASC(?label) LIMIT 20"
)?

let canonical: str = query.to_sparql()
let sse: str = query.to_sse()
let reparsed: sparql_parser.Query = sparql_parser.parse_query(canonical)?
```

### Configuring Base IRI, Default Prefixes, and Custom Aggregates

```blood
let parser: sparql_parser.SparqlParser = sparql_parser.SparqlParser.new()
    .with_base_iri("http://example.org/kb/v2/")?
    .with_prefix("ex", "http://example.org/ns#")?
    .with_custom_aggregate("http://example.org/ns#median")?

let q: sparql_parser.Query = parser.parse_query(
    "SELECT ?dept (ex:median(?salary) AS ?med) WHERE { <emp/1> ex:dept ?dept ; ex:salary ?salary } GROUP BY ?dept"
)?
```

### Parsing & Desugaring SPARQL 1.1 Updates

```blood
let upd: sparql_parser.Update = sparql_parser.parse_update(
    "PREFIX ex: <http://example.org/> WITH ex:g1 DELETE { ?s ex:old ?v } INSERT { ?s ex:new ?v } WHERE { ?s ex:old ?v } ; COPY ex:g1 TO ex:g2"
)?

let canonical_upd: str = upd.to_sparql()
let expanded: Vec<sparql_parser.UpdateOperation> = upd.to_graph_operations()
```

## Feature Coverage (W3C SPARQL 1.1)

| Area | Supported Features |
|---|---|
| **Prologue & IRIs** | `BASE <iri>`, `PREFIX pfx: <iri>`, RFC 3986 §5.2 relative IRI resolution + dot-segment removal, `\uXXXX`/`\UXXXXXXXX` escapes, `PN_LOCAL` escapes (`\_`, `\-`, `\.`, `%HH`), BCP-47 language tag normalization |
| **Query Forms** | `SELECT [DISTINCT\|REDUCED] (* \| ?v \| (expr AS ?v))`, `CONSTRUCT { ... }`, `CONSTRUCT WHERE { ... }`, `DESCRIBE (* \| vars/iris)`, `ASK`, `FROM`, `FROM NAMED` |
| **Graph Patterns** | `Bgp` (`a`, `;`, `,`, `[ ... ]`, `( ... )`, `[]`, `()`), `Path`, `Join`, `LeftJoin` (`OPTIONAL` + filter lifting), `Filter`, `Union`, `Graph`, `Service [SILENT]`, `Extend` (`BIND`), `Minus`, `Values` (single-var & tabular with `UNDEF`), nested `SubSelect`, `Group` (`GROUP BY`, `HAVING`), `OrderBy` (`ASC`/`DESC`), `Project`, `Distinct`, `Reduced`, `Slice` (`LIMIT`/`OFFSET`) |
| **Property Paths** | Full precedence: `\|`, `/`, `^`, `*`, `+`, `?`, `!(...)` (direct & inverse negated property sets), grouping `(...)`, `Sequence` & `Reverse` desugaring |
| **Expressions & Built-ins** | `\|\|`, `&&`, `=`, `!=`, `<`, `<=`, `>`, `>=`, `IN`, `NOT IN`, `+`, `-`, `*`, `/`, unary `!`/`+`/`-`, tight `<` disambiguation, all 46 W3C SPARQL 1.1 scalar built-ins (`BOUND`, `IF`, `COALESCE`, `EXISTS`, `NOT EXISTS`, `sameTerm`, `isIRI`/`isURI`, `isBLANK`, `isLITERAL`, `isNUMERIC`, `STR`, `LANG`, `DATATYPE`, `IRI`/`URI`, `BNODE`, `STRLEN`, `SUBSTR`, `UCASE`, `LCASE`, `STRSTARTS`, `STRENDS`, `CONTAINS`, `STRBEFORE`, `STRAFTER`, `ENCODE_FOR_URI`, `CONCAT`, `LANGMATCHES`, `REGEX`, `REPLACE`, `ABS`, `ROUND`, `CEIL`, `FLOOR`, `RAND`, `NOW`, `YEAR`..`SECONDS`, `TIMEZONE`, `TZ`, `MD5`..`SHA512`, `STRDT`, `STRLANG`, `UUID`, `STRUUID`) + custom IRI functions |
| **Aggregates** | `COUNT(*)`, `COUNT(DISTINCT *)`, `COUNT`, `SUM`, `MIN`, `MAX`, `AVG`, `SAMPLE`, `GROUP_CONCAT` (`DISTINCT`, `SEPARATOR = "..."`), custom aggregate IRIs |
| **SPARQL 1.1 Update** | `LOAD [SILENT] ... [INTO GRAPH ...]`, `CLEAR [SILENT]`, `DROP [SILENT]`, `CREATE [SILENT]`, `ADD`/`MOVE`/`COPY [SILENT] ... TO ...` (plus `to_graph_operations()` desugaring), `INSERT DATA`, `DELETE DATA`, `DELETE WHERE`, `[WITH] [DELETE] [INSERT] [USING [NAMED]] WHERE`, multi-operation `;` sequences with intervening prologues, shared blank-node label validation |
| **Formatters** | `Query.to_sparql()`, `Update.to_sparql()`, `GraphPattern.to_sparql()`, `Expression.to_sparql()`, `PropertyPathExpression.to_sparql()`, `Query.to_sse()`, `Update.to_sse()` |
| **Safety** | `MAX_DEPTH = 128` recursion limit, `std.SecureMap` HashDoS protection above 16 prefixes, semantic checks (duplicate `SELECT` vars, `BIND` override, `VALUES` arity, `SELECT *` with `GROUP BY`, blank-node scope isolation) |

## Verification

```bash
blood check
blood lint
blood test --engine vm
```

## Architecture

- `error.blood` — `MAX_DEPTH`, `Span`, `SparqlError` and `.format()`.
- `vocab.blood` — W3C RDF/XSD IRI constants and `@inline(always)` zero-alloc `NamedNode` helpers.
- `iri.blood` — 256-byte LUTs, zero-allocation IRI/language-tag validators, RFC 3986 §5.2 resolver, and string/IRI/PN_LOCAL unescapers.
- `term.blood` — RDF 1.1 terms, variables, triple/quad patterns, and `QueryDataset`.
- `algebra.blood` — SPARQL 1.1 algebra AST (`Query`, `Update`, `GraphPattern`, `Expression`, `PropertyPathExpression`, `AggregateExpression`, `OrderExpression`), in-scope variable analysis, and `Update.to_graph_operations()`.
- `lexer.blood` — Streaming `[u8]` lexer with O(1) `Copy` backtracking state and length-dispatched keyword classifier.
- `parser_state.blood` — Hybrid `PrefixTable`, parser state, collision-free synthetic identifiers, `new_join`, `build_bgp`, and property-path desugaring.
- `parser_expr.blood` — Property path and expression precedence parsers, all W3C built-ins, and aggregates.
- `parser.blood` — `SparqlParser` builder, top-level entry points (`parse_query`, `parse_query_with_base`, `parse_update`, `parse_update_with_base`), query forms, `GroupGraphPattern`, `TriplesBlock`, and Update forms.
- `format.blood` — Canonical round-trip SPARQL 1.1 and Jena SSE formatters.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `spargebra` 0.4.9 using identical fixtures, identical FNV-1a 64-bit output checksums (`1631658204910067815`), ABBA interleaving, and `5×` liveness gates. Full harness and all 108 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 104-sparql-parser Benchmark Workload (W3C SPARQL 1.1 Query Parsing & Algebra Construction)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.686 ms/call | 2.551 ms/call | **Blood 3.72× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2168 KiB | 2432 KiB | -11% |
| **Native ELF binary** (stripped release) | 409.8 KiB | 684.7 KiB | -40% |
| **Release build time** (cold) | 3.5s | 11.6s | 3.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.478 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 323.9 KiB / **91.4 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 178.3 KiB / **64.4 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (1.99s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.72× faster natively** (`0.686 ms` vs `2.551 ms`) and Blood runs **100% freestanding in WASM32** (`1.478 ms`, `64.4 KiB` `Oz` gz, `0` host imports), whereas `spargebra` 0.4.9 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -40% native ELF, and -11% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `oxigraph/oxigraph` (`spargebra`) and W3C SPARQL 1.1 specification references.
