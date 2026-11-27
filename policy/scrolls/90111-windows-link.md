crate: windows-link
examined-version: 0.2.1
what: One macro, `link!`, which defines an external function
  import — on Windows as a raw-dylib import (no import library
  needed at link time), so the windows-sys family can name Win32
  functions without .lib files.
own-tree: Zero. No dependencies of any kind, no build script
  (`build = false`).
needed-for: phext-serve's lock carries it only as the single
  dependency of windows-sys 0.61.2 (PASS), which tokio/mio/errno
  pull for Windows targets. Transitive only; appears in 11
  managed repos.
verdict: pass
reasoning: Examined from source — the entire crate is
  src/lib.rs, 39 lines, three cfg arms of one macro_rules
  definition, #![no_std], zero unsafe of its own (the macro
  emits an extern block; calling the declared functions is the
  consumer's unsafe, as with any FFI declaration). What it
  compiles to on Linux, stated plainly: nothing in phext-serve.
  windows-sys is target-gated to Windows, so on the Linux build
  neither windows-sys nor windows-link is compiled at all —
  windows-link exists in phext-serve's Cargo.lock only because
  the lock records the all-targets resolution. Even where it is
  compiled (Windows), the cfg(not(windows)) arm shows the shape:
  off Windows the macro degrades to a plain extern declaration
  with no raw-dylib attributes. A 39-line macro with no tree is
  the minimum possible shape for the raw-dylib mechanism
  windows-sys is built on.
audited-by: Emise, ashfall phext-serve audit, 2026-11-27, EE 1055.
