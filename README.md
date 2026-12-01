# ARMS REACH Website Network

This repository contains the public marketing sites for the ARMS REACH business ecosystem.

## Vercel project map

| Website | Domain | Vercel root directory |
|---|---|---|
| ARMS REACH Digital Agency | `armsreachdigital.agency` | `/` |
| ARMS REACH Complete | `armsreachdigital.com` | `sites/complete` |
| YAT?STATS corporate homepage | `yatstats.com` | `sites/yatstats` |
| REACH Golf Media | `wereachgolfers.armsreachdigital.agency` | `sites/reach-golf` |
| Golf Course Television Network | `gctv.armsreachdigital.agency` | `sites/gctv` |
| Pete Is My Agent | `peteismyagent.armsreachdigital.agency` | `sites/pete-agent` |
| ARMS REACH Insights | `blog.armsreachdigital.agency` | `sites/blog` |

The separate `mike_crozite_template` repository continues to power the network of school microsites such as `hamilton.az.yatstats.com`. It should not be replaced by the YAT?STATS corporate homepage in this repository.

## Brand structure

- **ARMS REACH Digital Agency**: custom strategy, branding, websites, implementation, partnerships, and fractional growth leadership.
- **ARMS REACH Complete**: productized, ready-to-run Automated Relationship Management System with industry editions and automated onboarding.
- **YAT?STATS**: baseball community and Fan Advancement ecosystem connecting schools, players, alumni, fans, and local co-branding partners.
- **REACH Golf Media / GCTV**: owned golf audiences and measurable media activation.
- **Pete Is My Agent**: selected sales, partnership, and business-development representation.

## YAT?STATS corporate site: canonical source and deployment

The YAT?STATS corporate site has one canonical production path:

- **Repository:** `ARMS-REACH-DIGITAL-AGENCY/armsreach`
- **Source directory:** `sites/yatstats`
- **Production branch:** `main`
- **Vercel project:** `armsreach-yatstats`
- **Production domain:** `https://yatstats.com`

Rules for all contributors and coding agents:

1. Do not edit `mike_crozite_template` for the corporate `yatstats.com` website. That separate repository powers the school microsite network at `*.yatstats.com`.
2. Do not treat `https://www.armsreachdigital.agency/sites/yatstats/` as a production YAT?STATS website. It is a legacy nested path and must redirect to `https://yatstats.com/`.
3. Do not use a feature or fix branch as the long-lived production source for YAT?STATS. Reconcile approved changes into `main/sites/yatstats`.
4. Before a corporate YAT?STATS production change, verify all four values above: repository, source directory, production branch, and Vercel project/domain.
5. A successful GitHub commit or preview is not completion. Verify the requested change on the public `https://yatstats.com` URL before reporting it live.
