**The good news:**  Dependabot will *initiate* the update of `hax-lib` just like any other dependency of our crates.

**The bad news:**  In our current [verification approach](Verification), we actually have three dependencies on hax:
1. The `cargo-hax` toolchain
2. The `hax-lib` crate directly, via our crates
3. The `hax-lib` crate transitively, via the [libcrux](https://github.com/celabshq/libcrux) crates on which we depend, which have their own `hax-lib` dependencies.

Dependabot tries to update (2), which propagates back to (1) both in CI and in local setup (see below).  It can't update (3), and sometimes we'll want to update `hax-lib` before libcrux does.

Let's say you're updating from hax v0.3.7 to hax v0.4.0....


## Build the new `hax` container image

As [documented](https://github.com/freedomofpress/securedrop-protocol#in-a-hax-container).  If you're starting from scratch rather than working on a Dependabot branch, just set `HAX_VER=0.4.0`. 


## Test extraction (and update if needed)

In `securedrop-protocol/protocol-minimal`, `CONTAINER=1 make extract` should work as usual.
* **If it produces a diff:** Commit it, or CI will warn you about the diff.
* **If it fails:** Our crate has some new incompatibility, probably with the `cargo-hax` toolchain, that will need to be investigated and resolved.


## Test libcrux extraction (and update if needed)

* Will this be prompted in CI?