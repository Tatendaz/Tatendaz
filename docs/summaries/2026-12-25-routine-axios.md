# Session: axios 1.22.0 in the card renderer

**Branch:** security/routine-2026-12-25
**Date:** 2026-12-25

## Prompts

1. Scheduled security routine (every 3 days): "Bump only the packages a finding names, to the LOWEST version that
   fixes it, and only versions published at least 7 days ago."

## Steps taken

- Ran osv-scanner, npm audit, gitleaks (last 7 days), zizmor, an IOC grep, an Actions health check and a read of the
  last 7 days of changes (bot README and SVG refreshes only). One finding: axios 1.21.1 (GHSA-26pv-57r2-4g6r).
- Moved the pin to 1.22.0 and updated the lockfile only. Reviewed the lockfile diff.
- Installed with `npm ci --ignore-scripts` and rendered a pin card to check the output did not change.

## Decisions

- 1.22.0, not 1.23.0: it is the lowest fix, and 1.23.0 is 3 days old.
- The `proxy-from-env` removal comes from axios 1.22.0's own manifest, so it is expected.
