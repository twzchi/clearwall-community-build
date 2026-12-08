# ClearWall Community Build

Unofficial Windows CI build recipe for **TinyWall 3.6.1**, distributed here under the distinct community-build name **ClearWall** to avoid confusion with official TinyWall releases.

This repository does not fork or modify the upstream repository. The workflow checks out upstream commit `1d295e7bbaca790a8dfec142bebc46253df7a28f`, applies `fix/fixes.patch`, restores the regression tests from `fix/tests.zip.b64`, runs all tests, builds the Release application, generates its application database, and creates an x86 MSI with WiX 3.

## Fixes

- Preserve wildcard templates and child-process inheritance during auto-learn rule merges (#148).
- Remove every stale generation belonging to a wildcard template, not only the latest match (#152).
- Require both valid Authenticode and the verified official publisher for updates.
- Reject invalid `CircularBuffer<T>` capacities and negative indices.
- Return an empty string instead of a possible null from `FirewallExceptionV3.ToString()`.

## Release artifacts

Each successful push to `main` creates a GitHub Release containing:

- `ClearWall-3.6.1-community-program.zip`: portable Release program directory.
- `ClearWall-3.6.1-community-x86.msi`: Windows installer.
- `regression-tests.txt`: test output.
- `SHA256SUMS.txt`: SHA-256 hashes for the ZIP and MSI.
- `LICENSE.txt`: upstream license.

**These are unofficial and unsigned builds. Successful compilation and regression tests are not equivalent to real firewall/WFP installation testing. Test in a non-production Windows environment first.**

Upstream project: <https://github.com/pylorak/TinyWall>
Upstream license: GPLv3 and the additional notices in `LICENSE.txt`.
