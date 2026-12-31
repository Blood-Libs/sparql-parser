# Changelog

All notable changes to `sparql_parser` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-Dependency Lexer & IRI Engine (`lexer.blood`, `iri.blood`, `vocab.blood`, `error.blood`):**
  - Streaming single-token-lookahead `[u8]` lexer with `Copy` `LexerState` O(1) backtracking, 256-byte `const` LUT classification (`LEX_CLASS`, `HEX_VAL`, `ASCII_LOWER`, `IRI_BAD`), and length-dispatched zero-allocation ASCII keyword classification covering all ~105 SPARQL 1.1 keywords and built-ins.
  - Full UTF-8 `PN_CHARS_BASE` / `PN_CHARS` / `VARNAME`, `PNAME_NS`, `PNAME_LN` (with `PN_LOCAL_ESC` and `%HH`), blank node labels, all four string literal forms (`'...'`, `"..."`, `'''...'''`, `"""..."""`), numeric literals (`integer`, `decimal`, `double`), and `#` comments.
  - Zero-allocation IRI and BCP-47 language tag validators, RFC 3986 §5.2 relative IRI resolution with dot-segment removal, and `\uXXXX`/`\UXXXXXXXX` + string escape unescaping.
  - Structured `SparqlError` diagnostics with byte offsets and `MAX_DEPTH = 128` recursion protection.
- **RDF 1.1 Terms & SPARQL 1.1 Algebra (`term.blood`, `algebra.blood`):**
  - Complete RDF 1.1 term hierarchy (`NamedNode`, `BlankNode`, `Variable`, `Literal` with `xsd:string` collapsing, `NamedOrBlankNode`, `Term`, `GroundTerm`, `NamedNodePattern`, `TermPattern`, `GroundTermPattern`, `GraphName`, `GraphNamePattern`, `GraphTarget`, `TriplePattern`, `Quad`, `GroundQuad`, `QuadPattern`, `GroundQuadPattern`, `QueryDataset`).
  - Full SPARQL 1.1 algebra (`Query`, `Update`, `UpdateOperation`, `GraphPattern`, `Expression`, `Function`, `PropertyPathExpression`, `AggregateExpression`, `AggregateFunction`, `AggregateBinding`, `OrderExpression`), W3C §18.2.1 in-scope variable analysis, and `Update.to_graph_operations()` desugaring for `ADD`/`COPY`/`MOVE`.
- **Recursive-Descent / Pratt Parser (`parser_state.blood`, `parser_expr.blood`, `parser.blood`):**
  - `SparqlParser` builder (`with_base_iri`, `with_prefix`, `with_custom_aggregate`) plus top-level `parse_query`, `parse_query_with_base`, `parse_update`, and `parse_update_with_base`.
  - Hybrid `PrefixTable`: zero-hash linear scan for <= 16 prefixes automatically promoting to HashDoS-resistant `std.SecureMap` above 16 prefixes.
  - All 4 Query forms (`SELECT`, `CONSTRUCT` / `CONSTRUCT WHERE`, `DESCRIBE`, `ASK`), `FROM`/`FROM NAMED`, all graph pattern operators (`Bgp`, `Path`, `Join`, `LeftJoin`/`OPTIONAL`, `Filter`, `Union`, `Graph`, `Service [SILENT]`, `Extend`/`BIND`, `Minus`, `Values`, nested `SubSelect`, `Group`/`GROUP BY`/`HAVING`, `OrderBy`, `Project`, `Distinct`/`Reduced`, `Slice`/`LIMIT`/`OFFSET`), full property path grammar + desugaring, full expression precedence + all 46 W3C scalar built-ins + all 7 standard aggregates + custom functions/aggregates, and all 10 SPARQL 1.1 Update forms with blank-node scope validation.
- **Canonical Formatters (`format.blood`):**
  - Re-parseable canonical SPARQL 1.1 formatters (`Query.to_sparql()`, `Update.to_sparql()`, `GraphPattern.to_sparql()`, `Expression.to_sparql()`, `PropertyPathExpression.to_sparql()`) and Jena SSE formatters (`Query.to_sse()`, `Update.to_sse()`).
- **Verification Suite (`query_tests.blood`, `expr_path_tests.blood`, `update_format_tests.blood`, `property_tests.blood`):**
  - 26 test suites covering all Query and Update forms, property paths, aggregates, subqueries, all built-ins, syntax/semantic error diagnostics, `MAX_DEPTH` guards, format→reparse round-trips, `@budget(max_heap_allocs: 0)` hot-path proofs, and `std.Tape` randomized property/fuzz tests.
