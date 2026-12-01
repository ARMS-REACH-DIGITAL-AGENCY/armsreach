# Repository deployment rules

## YAT?STATS corporate site

The canonical YAT?STATS corporate website is:

- Repository: `ARMS-REACH-DIGITAL-AGENCY/armsreach`
- Source: `sites/yatstats`
- Production branch: `main`
- Vercel project: `armsreach-yatstats`
- Production domain: `https://yatstats.com`

Do not use `mike_crozite_template` for the corporate site. That repository is reserved for the school microsite network at `*.yatstats.com`.

Do not deploy or treat `armsreachdigital.agency/sites/yatstats/` as canonical. That nested path is only a legacy consequence of the agency project using the repository root and must redirect to `yatstats.com`.

Do not keep production YAT?STATS content only on long-lived feature/fix branches. Reconcile approved changes into `main/sites/yatstats`.

Before reporting a YAT?STATS corporate change as complete, verify the public production URL on `yatstats.com`. A GitHub merge, Vercel preview, or branch deployment alone is not sufficient.
