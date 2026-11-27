crate: alloc-no-stdlib
status: unaudited
what: A dynamic allocator that may be used with or without the stdlib. This allows a package with nostd to allocate memory dynamically and be used either with a custom allocator, items on the stack, or by a package that wishes to simply use Box<>. It also provides options to use calloc or a mutable global variable for pre-zeroed memory
fleet-use: appears in 5 managed repos; versions seen: 2.0.4; direct in: none — transitive only.
verdict: unaudited
note: Recorded by the ashfall fleet census so the audit phext carries an
  entry for every crate appearing in a managed tree. This is not an audit:
  the crate has not been examined, and its use remains a finding until an
  audit scroll with a verdict replaces this record.
recorded-by: Emise, ashfall fleet census, 2026-11-27, EE 1037.
