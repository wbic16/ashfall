crate: zeroize
status: unaudited
what: Securely clear secrets from memory with a simple trait built on stable Rust primitives which guarantee memory is zeroed using an operation will not be 'optimized away' by the compiler. Uses a portable pure Rust implementation that works everywhere, even WASM, with `asm!` optimizations on select platforms
fleet-use: appears in 13 managed repos; versions seen: 1.6.0, 1.8.2, 1.9.0, 1.9.1, 1.9.2; direct in: openfang.
verdict: unaudited
note: Recorded by the ashfall fleet census so the audit phext carries an
  entry for every crate appearing in a managed tree. This is not an audit:
  the crate has not been examined, and its use remains a finding until an
  audit scroll with a verdict replaces this record.
recorded-by: Emise, ashfall fleet census, 2026-11-27, EE 1037.
