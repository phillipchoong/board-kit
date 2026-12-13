## Context
Nightly scan tasks#4425: GHSA-3g3m-2fjr-6pw4, npm `glob` 10.5.0 in package-lock.json (dev dep via js-beautify, which pins ^10).
## What to do
Override `glob` to a patched version; regenerate lock with npm 11; run tests and build.
## Out of scope
Other audit findings (ws, etc.).
## Report back
PR link; `npm audit` no longer lists GHSA-3g3m-2fjr-6pw4.
