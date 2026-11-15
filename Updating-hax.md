Let's say you're updating from hax v0.4.0 to hax v0.4.1....

**The good news:**  Dependabot will *initiate* the update of `hax-lib` just like any other dependency of our crates.  Or you can do it manually:

```sh-session
user@sd:~/securedrop-protocol/securedrop-protocol$ cargo update -p hax-lib@0.4.0 --precise 0.4.1 -Z unstable-options --breaking
warning: profiles for the non root package will be ignored, specify profiles at the workspace root:
package:   /home/user/securedrop-protocol/securedrop-protocol/protocol-minimal/Cargo.toml
workspace: /home/user/securedrop-protocol/securedrop-protocol/Cargo.toml
    Updating crates.io index
    Updating hax-lib v0.4.0 -> v0.4.1
    Updating hax-lib-macros v0.4.0 -> v0.4.1
    Updating hax-lib-macros-types v0.4.0 -> v0.4.1
note: pass `--verbose` to see 80 unchanged dependencies behind latest
user@sd:~/securedrop-protocol/securedrop-protocol$ make vet  # ...and update exemptions as needed.
```

**The bad news:**  In our current [verification approach](Verification), we actually have three dependencies on hax:
1. The `cargo-hax` toolchain
2. The `hax-lib` crate directly, via our crates
3. The `hax-lib` crate transitively, via the [libcrux](https://github.com/celabshq/libcrux) crates on which we depend, which have their own `hax-lib` dependencies.

Dependabot tries to update (2), which propagates back to (1) both in CI and in local setup (see below).  It can't update (3), and sometimes we'll want to update `hax-lib` before libcrux does.


## Build the new `hax` container image

As [documented](https://github.com/freedomofpress/securedrop-protocol#in-a-hax-container).  If you're starting from scratch rather than working on a Dependabot branch, just set `HAX_VER=0.4.0`. 


## Test extraction (and update if needed)

In `securedrop-protocol/protocol-minimal`, `CONTAINER=1 make extract` should work as usual.
* **If it produces a diff:** Commit it and push it to the Dependabot branch, or CI will warn you about the diff in the [`Confirm no diff from committed proofs` step](https://github.com/freedomofpress/securedrop-protocol/blob/9d5b3abbb5eaf60d389d8ef199c4e442726b65fe/.github/workflows/hax.yml#L76-L78).
* **If it fails:** Our crate has some new incompatibility with the new hax version, probably with the `cargo-hax` toolchain, that will need to be investigated and resolved.


## Test libcrux extraction (and update if needed)

In `securedrop-protocol/protocol-minimal/proofs/fstar/models`, `CONTAINER=1 make libcrux` should work as usual.
* **If it produces a diff:** Commit it and push it to the Dependabot branch, or CI will warn you about the diff in the [`Libcrux extraction completes and is reproducible` step](https://github.com/freedomofpress/securedrop-protocol/blob/9d5b3abbb5eaf60d389d8ef199c4e442726b65fe/.github/workflows/hax.yml#L84-L88).
* **If it fails:** One or more of the libcrux crates has some incompatibility with the new hax version that will need to be addressed, probably by reporting upstream to [`celabshq/libcrux`](https://github.com/celabshq/libcrux) and waiting for a new release of libcrux itself.