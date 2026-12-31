# `sparql_parser` — W3C SPARQL 1.1 Query & Update Parser, Algebra & Formatter in Pure Blood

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

## Credits & License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `oxigraph/oxigraph` (`spargebra`) and W3C SPARQL 1.1 specification references.
