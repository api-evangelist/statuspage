# Statuspage

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Statuspage by Atlassian is a hosted status page and incident communication platform that helps companies communicate real-time service status, incident updates, scheduled maintenance, and component health to customers and internal stakeholders. It supports public and private pages, audience-specific pages, subscriber notifications via email, SMS, webhooks, Slack, and Teams, and 150+ third-party component integrations. The Statuspage REST API provides programmatic access to pages, components, incidents, maintenances, metrics, subscribers, and users authenticated with an OAuth-prefixed API key.

**Areas:** Status Pages · Incident Communication · Incident Management · Uptime · Reliability · Atlassian · Monitoring

## Statuspage on APIs.io

Everything profiled for Statuspage is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/statuspage/](https://apis.io/providers/statuspage/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Statuspage Manage API](https://apis.io/apis/statuspage/manage-api/) — REST API for managing Statuspage pages, components, component groups, incidents, incident templates, scheduled maintenances, metrics, subscribers, users,…
- [Statuspage Status API (v2)](https://apis.io/apis/statuspage/status-api/) — Public, read-only REST API exposed by every Statuspage at /api/v2 that returns current status, components, incidents, maintenances, and uptime data as JSON.…
- [Statuspage Webhook Notifications](https://apis.io/apis/statuspage/webhooks/) — Outbound webhook notifications Statuspage POSTs to subscriber endpoints for component status changes, incident lifecycle updates, and scheduled maintenance…
- [Statuspage Pages API](https://apis.io/apis/statuspage/statuspage-pages-api/) — The Pages API from Statuspage — 17 operation(s) for pages.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Statuspage Webhook Notifications](https://apis.io/asyncapis/statuspage/statuspage-webhooks-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/statuspage/webhook](https://apis.io/channels/statuspage/statuspage-webhook/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Statuspage Agentic Access](https://apis.io/agentic-access/statuspage/statuspage-agentic-access/)

#### Collections (2)

Postman and Open Collection request collections.

- [Statuspage REST API](https://apis.io/collections/statuspage/open-statuspage/)
- [Statuspage REST Pages API](https://apis.io/collections/statuspage/open-statuspage-pages-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Statuspage Pages Api Phrasing Overlay](https://apis.io/overlays/statuspage/statuspage-pages-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Statuspage — asyncapi rules](https://apis.io/rules/statuspage/statuspage-asyncapi-spectral-rules/)
- [Statuspage API Rules](https://apis.io/rules/statuspage/statuspage-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Statuspage Authentication](https://apis.io/security/statuspage/statuspage-authentication/)
- [Statuspage Domain Security](https://apis.io/security/statuspage/statuspage-domain-security/)
- [Statuspage Trust Center](https://apis.io/security/statuspage/statuspage-trust-center/)
- [Statuspage Vulnerability Disclosure](https://apis.io/security/statuspage/statuspage-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Statuspage Plans Pricing](https://apis.io/plans/statuspage/statuspage-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.atlassian.com/software/statuspage)
- [Documentation](https://support.atlassian.com/statuspage/)
- [Getting started](https://developer.atlassian.com/cloud/jira/platform/getting-started-with-connect/)
- [Pricing](https://www.atlassian.com/software/statuspage/pricing)
- [Support](https://support.atlassian.com/statuspage/)
- [Changelog](https://developer.atlassian.com/changelog/)
- [Blog](https://www.atlassian.com/blog)
- [Security](https://www.atlassian.com/software/jira/security)
- [Compliance](https://www.atlassian.com/trust)
- [Privacy policy](https://www.atlassian.com/legal/privacy-policy)
- [GitHub](https://github.com/StatusPage)
- [Status](https://status.developer.atlassian.com)

## API Evangelist rating

**Kin Score 36.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 64.3 |
| Contract quality | 50.8 |
| Contract governance | 11.4 |
| Operational transparency | 14.3 |
| Developer ergonomics | 42.9 |
| Access clarity | 25.5 |

**Agent readiness 19.7** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 22.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/statuspage/](https://apis.io/providers/statuspage/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Statuspage: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/statuspage/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
