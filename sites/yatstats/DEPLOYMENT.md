# YAT?STATS deployment isolation

The corporate YAT?STATS site is deployed from `main/sites/yatstats` by the Vercel project `armsreach-yatstats`.

Vercel project isolation:
- `armsreach-yatstats` owns `sites/yatstats`.
- `armsreach-complete` ignores commits that do not change `sites/complete`.
- `armsreach` ignores commits whose changes are confined to `sites/yatstats` and/or `sites/complete`.

This file exists as durable deployment documentation for future coding agents. The canonical production rules remain in the repository-root `AGENTS.md`.
