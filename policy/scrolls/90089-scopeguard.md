crate: scopeguard
status: unaudited
what: A RAII scope guard that will run a given closure when it goes out of scope, even if the code between panics (assuming unwinding panic). Defines the macros `defer!`, `defer_on_unwind!`, `defer_on_success!` as shorthands for guards with one of the implemented strategies.
fleet-use: appears in 12 managed repos; versions seen: 1.1.0, 1.2.0; direct in: none — transitive only.
verdict: unaudited
note: Recorded by the ashfall fleet census so the audit phext carries an
  entry for every crate appearing in a managed tree. This is not an audit:
  the crate has not been examined, and its use remains a finding until an
  audit scroll with a verdict replaces this record.
recorded-by: Emise, ashfall fleet census, 2026-11-27, EE 1037.
