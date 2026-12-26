## Context
Nightly security scan (board task phillipchoong/tasks#4747): npm `ws` 8.21.3 in `package-lock.json`,
advisory GHSA-37g9-w4hg-h9qr (high). Fixed in 8.23.0. `ws` is a transitive dev dependency.

## What to do
Branch `task/4747-security-scan-1-new-finding`. Lift `ws` to >= 8.23.0 in the lock file
(`npx -y npm@11`; npm 10.9 crashes here). `npm test` and `npm run build` green.

Acceptance criteria:
- Each listed package is upgraded to a version with no listed advisory, and the lock file change is merged.
- The next nightly scan of this repo reports none of the findings listed here.

## Out of scope
Advisories not listed in the task. Version and CHANGELOG.md.

## Report back
PR link, resolved `ws` version, test and build results.
