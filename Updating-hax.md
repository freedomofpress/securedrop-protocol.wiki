**The good news:**  Dependabot will *initiate* the update of `hax-lib` just like any other dependency of our crates.

**The bad news:**  In our current [verification approach](Verification), we actually have two `hax-lib` dependencies:
1. Directly, in our crates
2. Transitively, via the [libcrux](https://github.com/celabshq/libcrux) crates on which we depend, which have their own `hax-lib` dependencies.

Dependabot tries to update (1).  It can't update (2), and sometimes we'll want to update `hax-lib` before libcrux does.


## Build the new `hax` image

## Test extraction (and update if needed)

* Will this be prompted in CI?

## Test libcrux extraction (and update if needed)

* Will this be prompted in CI?