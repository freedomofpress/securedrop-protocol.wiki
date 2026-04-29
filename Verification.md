This page is internal (although public) documentation for _how_ we aim to
achieve the verification goals described in the outward-facing [`SOUNDNESS.md`].

## Overview

```sh-session
securedrop-protocol/securedrop-protocol/
├── bench                   # Not verified; depends on protocol-minimal
│   ├── benches
│   ├── js
│   ├── src
│   └── www
├── pkg                     # Wasm output
└── protocol-minimal        # Depends on hax for verification
    ├── proofs
    │   └── fstar           # hax's default back end (at least until Lean takes over)
    │       ├── extraction  # F* modules (*.fst) extracted automatically (with our annotations) from
    │       │               # protocol-minimal
    │       └── models      # F* interfaces (*.fst) extracted from our dependencies ("interfaces")
    │                       # or generated less deterministically ("stubs")
    ├── src                 # Crate source, including hax annotations
    │   ├── keys
    │   ├── primitives
    │   └── wire
    └── tests               # Not verified
```

[`SOUNDNESS.md`]: https://github.com/freedomofpress/securedrop-protocol/blob/main/SOUNDNESS.md
