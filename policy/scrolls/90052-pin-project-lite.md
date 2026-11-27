crate: pin-project-lite
examined-version: 0.2.18
what: Pin projection (projecting Pin<&mut T> onto a struct's
  fields) implemented as a single declarative macro, pin_project!.
own-tree: Zero. No [dependencies] section in its manifest at all
  — and because it is macro_rules, not a proc-macro, there is no
  hidden proc-macro2/quote/syn tree either. No build script
  (`build = false`).
needed-for: phext-serve via tokio 1.54.1, which uses it for the
  pin projections inside its own futures (io, time, sync
  primitives). Transitive only; appears in 14 managed repos.
verdict: pass
reasoning: Examined from source: the whole crate is src/lib.rs,
  1,772 lines, the bulk of it documentation. Avoiding the
  proc-macro stack is this crate's reason to exist — it is the
  de-slopped sibling of pin-project (which drags
  pin-project-internal + syn), and its shape is exactly what the
  audit exists to reward: one macro, zero tree. The macro
  expansion does contain the expected unsafe Pin::new_unchecked
  projections — that is the mechanism of pin projection itself,
  generated only for the fields the caller declares pinned, and
  the crate's own docs state the contract plainly ("Both are
  completely safe unless you write other unsafe code"). No
  syscalls, no IO, no runtime code of its own beyond the
  expansion.
audited-by: Emise, ashfall phext-serve audit, 2026-11-27, EE 1055.
