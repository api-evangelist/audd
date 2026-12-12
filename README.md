# AudD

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

AudD is a music recognition service. Its REST API identifies songs from short audio clips, uploaded files or URLs on api.audd.io, scans audio and video files of any length on the enterprise endpoint (enterprise.audd.io), monitors live audio streams with results delivered by callback or longpoll, and adds an account's own tracks to a custom catalog (special access). Matches return track metadata (artist, title, album, ISRC) with optional Apple Music, Spotify, Deezer and MusicBrainz data.

**Areas:** Music · Music Recognition · Audio · Fingerprinting · Audio Identification · Content Analysis · Copyright Protection · Stream Monitoring · API

## AudD on APIs.io

Everything profiled for AudD is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/audd/](https://apis.io/providers/audd/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [AudD Custom Catalog API](https://apis.io/apis/audd/audd-custom-catalog-api/) — Add your own tracks to a custom recognition catalog (special access).
- [AudD Streams API](https://apis.io/apis/audd/audd-streams-api/) — Live audio stream monitoring - add and manage streams, with recognition results delivered by callback URL or longpoll.
- [AudD Agent payments API](https://apis.io/apis/audd/audd-agent-payments-api/) — The Agent payments API from AudD — 3 operation(s) for agent payments.
- [AudD Account API (OAuth) API](https://apis.io/apis/audd/audd-account-api-oauth-api/) — The Account API (OAuth) API from AudD, for account api (oauth).
- [AudD Recognition API](https://apis.io/apis/audd/audd-recognition-api/) — The Recognition API from AudD, for recognition.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Audd Webhooks](https://apis.io/asyncapis/audd/audd-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [audd](https://apis.io/servers/audd/audd/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [AudD Agentic Access](https://apis.io/agentic-access/audd/audd-agentic-access/)

#### JSON Schema (8)

The data models the API reads and writes.

- [CustomCatalogUploadSuccessResponse](https://apis.io/schemas/audd/audd-custom-catalog-upload-success-response/)
- [EnterpriseSuccessResponse](https://apis.io/schemas/audd/audd-enterprise-success-response/)
- [ErrorResponse](https://apis.io/schemas/audd/audd-error-response/)
- [GetCallbackUrlSuccessResponse](https://apis.io/schemas/audd/audd-get-callback-url-success-response/)
- [GetStreamsSuccessResponse](https://apis.io/schemas/audd/audd-get-streams-success-response/)
- [LongpollResponse](https://apis.io/schemas/audd/audd-longpoll-response/)
- [RecognizeSuccessResponse](https://apis.io/schemas/audd/audd-recognize-success-response/)
- [StreamMutationSuccessResponse](https://apis.io/schemas/audd/audd-stream-mutation-success-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Audd Context](https://apis.io/jsonld/audd/audd-context/)

#### Collections (3)

Postman and Open Collection request collections.

- [AudD Music Recognition Custom catalog API](https://apis.io/collections/audd/open-audd-custom-catalog-api/)
- [AudD Music Recognition API](https://apis.io/collections/audd/open-audd-recognition-api/)
- [AudD Music Recognition Streams API](https://apis.io/collections/audd/open-audd-streams-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [AudD API Rules](https://apis.io/rules/audd/audd-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [AudD Authentication](https://apis.io/security/audd/audd-authentication/)
- [AudD Domain Security](https://apis.io/security/audd/audd-domain-security/)
- [AudD Vulnerability Disclosure](https://apis.io/security/audd/audd-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [AudD Scopes](https://apis.io/scopes/audd/audd-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [AudD Plans Pricing](https://apis.io/plans/audd/audd-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [AudD Rate Limits](https://apis.io/rate-limits/audd/audd-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [AudD Finops](https://apis.io/finops/audd/audd-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://audd.io/)
- [Documentation](https://docs.audd.io/)
- [Getting started](https://docs.audd.io/mcp)
- [API reference](https://audd.io/llms.txt)
- [Pricing](https://audd.io/pricing/)
- [Terms of service](https://audd.io/terms/)
- [Privacy policy](https://audd.io/privacy/)
- [GitHub](https://github.com/AudDMusic)
- [Status](https://status.audd.io/)

## API Evangelist rating

**Kin Score 30.3** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 76.7 |
| Contract quality | 59.9 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 26.2 |
| Access clarity | 6.4 |

**Agent readiness 59.0** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | yes |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | yes |
| Consent Identity | deployed |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | yes |
| Markdown Negotiation | na |
| Unattended Agent Grants | served (partial credit) |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/audd/](https://apis.io/providers/audd/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for AudD: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/audd/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
