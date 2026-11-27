crate: phext-serve
examined-version: 0.1.0 (in-tree, wbic16/ravel phext/serve)
what: First-party serving machinery for the phext graph layer:
  the SPARQL subset evaluator in-process (src/sparql.rs, 4,557
  lines — the construct set enumerated in phext/SPARQL-SUBSET.md),
  a shared bare-tokio HTTP/1.1 layer (src/http.rs — one accept
  loop, one task per connection, Content-Length bodies), the
  phext-serve binary (a holo-phext store host: SQ-compatible REST
  plus /txn /quads /query with checkpointing) and the phext-sparql
  line-protocol binary for non-Rust callers. Relocated from
  phext-lattice in the 2026-11-26 de-slop (see phext/DESLOP.md).
own-tree: 4 direct externals, each audited separately in this
  phext: libphext 0.6.6 (PASS), holo-phext 0.2.5 (PASS, vendored
  in-tree at vendor/holo-phext, rev bafed5f), serde_json (PASS),
  tokio (PASS). Its transitive closure is 27 packages, all PASS.
needed-for: The graph layer's library seat. ravel's Store,
  SPARQL evaluation, and both HTTP servers (phext-serve's own and,
  since the leg-D axum removal, raveld's daemon surface via
  phext_serve::http) run on this crate; there is no second
  implementation of any of it in the tree.
verdict: pass
reasoning: First-party code, examined the way the tree was
  examined: this audit's author has read the crate end-to-end
  across the de-slop relocation (leg C) and this leg — lib.rs,
  sparql.rs, http.rs (factored out of the binary's proven server
  code this leg so raveld could share it), and both binaries.
  Its own sources contain no `unsafe` at all (grep-verified
  2026-11-27): the one unsafe-bearing surface it touches is
  memory-mapping inside libphext/holo-phext, each audited under
  its own scroll. Behaviour is pinned by its 30 in-crate tests,
  the ravel harness (72/72 end-to-end checks against the binary),
  and the differential suite against the phext-lattice original.
  Refusing it would refuse ravel's own serving layer; the honest
  audit is this record of what it is and what it stands on.
audited-by: Emise, ravel ashfall convergence (leg D), 2026-11-27, EE 1061.
