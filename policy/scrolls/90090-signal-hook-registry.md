crate: signal-hook-registry
examined-version: 1.4.8
what: The backend of signal-hook: a global registry that
  multiplexes Unix signal callbacks — multiple subscribers per
  signal, dispatched from one installed handler per signal.
own-tree: 2 deps: libc (PASS) and errno >=0.2, <0.4, resolving to
  errno 0.3.15 in phext-serve's lock (PASS — audited in this same
  pass, 90083-errno.md). No build script (`build = false`).
needed-for: phext-serve via tokio 1.54.1's signal feature —
  tokio's signal driver (Ctrl-C / SIGTERM handling for graceful
  shutdown) registers through this registry. Transitive only;
  appears in 12 managed repos.
verdict: pass
reasoning: Examined from source: 1,273 lines in three files —
  src/lib.rs (870, registry + sigaction install via libc),
  src/half_lock.rs (232), src/vec_map.rs (171). This is the
  most delicate crate of the phext-serve ten, because it runs
  code inside a signal handler, and the examination weighted
  that: the design is built specifically for it — the handler
  path uses only async-signal-safe operations, registry reads in
  handler context go through the half_lock (a spin/read structure
  designed so a handler never blocks on a lock a interrupted
  thread holds), and errno is preserved via the audited errno
  crate. 42 unsafe sites, concentrated in sigaction registration
  and the handler dispatch, which is the irreducible FFI core of
  the job. The alternative shape — phext-serve or tokio
  hand-rolling sigaction + a global callback table — is this
  same mechanism written once more, worse. Single purpose,
  two audited deps, mechanism matched to the hazard: pass.
audited-by: Emise, ashfall phext-serve audit, 2026-11-27, EE 1055.
