# Feature: axios 1.22.0 in the card renderer

**Branch:** security/routine-2026-12-25
**Date:** 2026-12-25

## Summary

`scripts/statsenv` pins axios 1.21.1. It has GHSA-26pv-57r2-4g6r (moderate): `allowAbsoluteUrls: false` can be
bypassed when `baseURL` is only `/`, so a request can go to another host. 1.22.0 is the lowest fix on the 1.x line.
It was published on 2026-12-02, 23 days ago.

## What changed

- `scripts/statsenv/package.json`: axios `1.22.0`.
- `scripts/statsenv/package-lock.json`: axios 1.21.1 to 1.22.0. axios 1.22.0 no longer depends on `proxy-from-env`,
  so that entry leaves the lockfile. No other package changes.

## Proof

- `npm audit --package-lock-only`: 0 vulnerabilities. osv-scanner: no issues.
- `npm ci --ignore-scripts`, then `scripts/render_pin.mjs` renders the claude-usage pin card byte for byte the same as
  the committed `assets/pin-claude-usage.svg`.
