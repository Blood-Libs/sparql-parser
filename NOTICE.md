# Third-Party Notices and Specification References

`sparql_parser` (`github:Blood-Libs/sparql-parser`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk/network I/O, zero external dependencies, compatible with Native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Design & Algebra Parity Reference

### Oxigraph `spargebra` (`oxigraph/oxigraph`, `lib/spargebra`)
- **Repository:** <https://github.com/oxigraph/oxigraph> (`lib/spargebra/`)
- **Audited upstream commit SHA:** `b3b209d73d7d600cc34ec31e77933054c92fb540`
- **Benchmark parity reference crate:** `spargebra` `v0.4.9` (paired with `oxrdf` `v0.3.6`) on crates.io
- **Authors:** Tpt (`thomas@pellissier-tanon.fr`) and Oxigraph contributors
- **License:** Dual-licensed under **MIT OR Apache-2.0**
- **Usage:** Studied for SPARQL 1.1 algebra structure (`Query`, `Update`, `GraphPattern`, `Expression`, `PropertyPathExpression`, `AggregateExpression`, `OrderExpression`, `QueryDataset`), BGP fusion (`new_join`), property-path desugaring, `OPTIONAL` filter lifting, `SELECT`/`GROUP BY`/`HAVING`/`ORDER BY`/`Project`/`Distinct`/`Slice` layering, and SSE formatting conventions to guarantee bit-for-bit algebra parity in cross-language benchmarks. No Rust source code was copied into this Blood package.

## Open W3C & IETF Specifications Implemented

1. **W3C SPARQL 1.1 Query Language** — W3C Recommendation, 21 March 2013 (<https://www.w3.org/TR/sparql11-query/>): grammar (§19.8), query forms (`SELECT`, `CONSTRUCT`, `DESCRIBE`, `ASK`), dataset clauses, property paths (§9), aggregates (§11), subqueries (§12), expressions and built-in functions (§17), and SPARQL algebra translation (§18.2).
2. **W3C SPARQL 1.1 Update** — W3C Recommendation, 21 March 2013 (<https://www.w3.org/TR/sparql11-update/>): `LOAD`, `CLEAR`, `DROP`, `CREATE`, `ADD`, `MOVE`, `COPY`, `INSERT DATA`, `DELETE DATA`, `DELETE WHERE`, and `DELETE`/`INSERT` modify operations.
3. **W3C SPARQL 1.1 Federated Query** — W3C Recommendation, 21 March 2013 (<https://www.w3.org/TR/sparql11-federated-query/>): `SERVICE` and `SERVICE SILENT`.
4. **W3C RDF 1.1 Concepts and Abstract Syntax** — W3C Recommendation, 25 February 2014 (<https://www.w3.org/TR/rdf11-concepts/>): IRIs, blank nodes, literals (`xsd:string` collapsing, `rdf:langString`), triples, and quads.
5. **RFC 3986** — *Uniform Resource Identifier (URI): Generic Syntax* (January 2005), §5.2 relative reference resolution and dot-segment removal.
6. **BCP 47 (RFC 5646)** — Language tag syntax validation and lowercase canonicalization.
7. **Apache Jena SSE** — SPARQL S-Expression syntax (<https://jena.apache.org/documentation/notes/sse.html>) for algebra debugging (`to_sse()`).

## License

This implementation is licensed under the MIT License — see [LICENSE](LICENSE).
