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
├── pkg                         # Wasm output
└── protocol-minimal            # Depends on hax for verification...
    ├── Makefile                # ...configured here.
    ├── proofs
    │   └── fstar               # hax's default back end (at least until Lean takes over)
    │       ├── extraction      # F* modules (*.fst) extracted automatically (with our annotations) from
    │       │                   # protocol-minimal
    │       └── models          # F* modules (*.fsti) extracted from our dependencies ("interfaces")
    │           │               # or generated less deterministically ("stubs")...
    │           └── Makefile    # ...configured here.
    ├── src                 # Crate source, including hax annotations
    │   ├── keys
    │   ├── primitives
    │   └── wire
    └── tests               # Not verified
```

## How are F\* modules extracted from `protocol-minimal`?

According to the crate-level `Makefile`. For now, by default nothing is
extracted:

```make
HAX_TARGETS := -**
```

We can work inside-out. As we determine that individual crate members satisfy
hax's limitations on [supported Rust], we can add them to this list, down to
individual functions:

```make
HAX_TARGETS += +securedrop_protocol_minimal::primitives::dh_akem::typed
HAX_TARGETS += +securedrop_protocol_minimal::primitives::mlkem::typed
HAX_TARGETS += +securedrop_protocol_minimal::primitives::xwing::typed
HAX_TARGETS += +securedrop_protocol_minimal::primitives::x25519::typed
```

## How are F\* interfaces extracted from our dependencies?

Much the same way, in the `models`-level `Makefile`. We can build up a list for
each dependency:

```make
LIBCRUX_ECDH_TARGETS := -**
LIBCRUX_ECDH_TARGETS += +libcrux_ecdh::Error
LIBCRUX_ECDH_TARGETS += +libcrux_ecdh::*::PrivateKey
LIBCRUX_ECDH_TARGETS += +libcrux_ecdh::*::PublicKey
LIBCRUX_ECDH_TARGETS += +libcrux_ecdh::*::SharedSecret
```

These targets are passed to hax with the `--interfaces` flag. This tells hax to
extract F\* [interfaces] for the specified crate members, plus any pre- and
post-conditions they may require from or provide to their callers (i.e., in
their own hax annotations) so that we don't have to prove them too.

## What about crates that don't extract cleanly?

In some cases we can still extract the crate members we need as signatures only,
via the `+:` operator:

```make
LIBCRUX_TRAITS_TARGETS += +:libcrux_traits::kem::owned::Kem
```

This axiomatizes these crate members' types, pre- and post-conditions, etc.

In other cases ([e.g.][securedrop-protocol#232]), failing extraction is either a
bug in hax itself or a failure of the dependency to meet hax's limitations. In
many cases Claude can generate adequate "stub" models to let us refer to the
dependency's members until the crate extracts more cleanly. The downside of
stubbing models is that they (a) don't correspond to the crate's actual
implementation and (b) can't be re-extracted or updated deterministically, so
extracting is preferable when possible.

## What can we verify (prove) this way?

Here's what we know how to do now:

| If we...                                                                                    | then we know that...                               | ...which helps assure against...                            |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------- |
| Extract a crate/module/member                                                               | It can't panic                                     | Denial of service; secret-dependent oracles                 |
| Translate assertions into hax annotations (pre- and post-conditions, loop invariants, etc.) | These properties are enforced at verification time | Denial of service; secret-dependent oracles; logical errors |

**Honorable mention:** On top of Rust's memory safety, the functional style hax
encourages _discourages_ mutability, which makes protocol state and information
flow easier to reason about.

Here's what we're still looking into:

1. Verified parsing

2. Bridging the Rust implementation to the Tamarin models (via hax's extraction
   to ProVerif)

3. (1)+(2) = "injective construction": Every bytestring the Rust implementation
   will accept corresponds one-to-one with an abstract message in the model.

[interfaces]: https://fstar-lang.org/tutorial/book/part3/part3_interfaces.html#interfaces
[securedrop-protocol#232]: https://github.com/freedomofpress/securedrop-protocol/issues/232
[`SOUNDNESS.md`]: https://github.com/freedomofpress/securedrop-protocol/blob/main/SOUNDNESS.md
[supported Rust]: https://github.com/cryspen/hax?tab=readme-ov-file#supported-subset-of-the-rust-language
