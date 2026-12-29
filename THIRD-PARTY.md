# Third-party notices

This repository does **not** redistribute source code from upstream projects. Upstream sources are cloned at build time inside the CI runner or a scratch directory that is not committed.

## Blood Browser

- Project: Blood Browser — https://github.com/context-dot-dev/blood-browser
- Copyright: Context.dev and the Blood Browser contributors
- License: MIT (see the `LICENSE` file in that repository)
- Used for: the browser being built here; the pinned tag is recorded in `docs/01-事实与判据.md` and in the CI workflow.

## Blood (language toolchain)

- Project: Blood — https://github.com/anomalyco/blood
- License: see that repository
- Used for: compiling `.blood` sources. The pinned version is the one the upstream repository declares in its `workspace.blood` file.

## zig

- Project: zig — https://ziglang.org
- License: MIT
- Used for: the `clang` shim on a machine without MSVC / Windows SDK — `clang` invocations are forwarded to `zig cc`.

Trademarks and names belong to their respective owners. Nothing here implies endorsement by the upstream projects.
