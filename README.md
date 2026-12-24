# Liveblocks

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

Liveblocks is a real-time collaboration platform that provides ready-made building blocks for multiplayer experiences, including presence, broadcast events, shared storage (LiveObject/LiveList/LiveMap), comments and threads, notifications, and Yjs-based collaborative documents. It exposes a public authorization endpoint, a server-side private REST API, and SDKs for React, JavaScript, Node.js, Python, Redux, Zustand, and Yjs.

**Areas:** Real-Time · Collaboration · Multiplayer · Presence · CRDT · Yjs · Comments · Threads · Notification · WebSocket

## Liveblocks on APIs.io

Everything profiled for Liveblocks is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/liveblocks/](https://apis.io/providers/liveblocks/)** — or go straight to one of the APIs or properties below.

### APIs (13)

- [Liveblocks Authorization API](https://apis.io/apis/liveblocks/authorization-api/) — Public-facing authorization endpoint used by client SDKs to exchange a server-issued token for a Liveblocks session. Supports access token and ID token…
- [Liveblocks Realtime Client API](https://apis.io/apis/liveblocks/realtime-client-api/) — WebSocket-based client API exposed through Liveblocks client SDKs for React, JavaScript, Redux, Zustand, Vue (community), and Yjs. Provides presence,…
- [Liveblocks Comments API](https://apis.io/apis/liveblocks/liveblocks-comments-api/) — Server-side REST operations for managing Liveblocks threads, comments, reactions, thread subscriptions and comment attachments.
- [Liveblocks Storage API](https://apis.io/apis/liveblocks/liveblocks-storage-api/) — Server-side REST operations for reading, initializing, patching and deleting a room's Liveblocks Storage document and uploading Storage files.
- [Liveblocks Yjs API](https://apis.io/apis/liveblocks/liveblocks-yjs-api/) — Server-side REST operations for reading and updating the Yjs document stored in a Liveblocks room.
- [Liveblocks AI API](https://apis.io/apis/liveblocks/liveblocks-ai-api/) — Server-side REST operations for managing Liveblocks AI resources such as AI copilots and knowledge sources.
- [Liveblocks Auth API](https://apis.io/apis/liveblocks/liveblocks-auth-api/) — Server-side REST operations for issuing access tokens and ID tokens that authorize users to join Liveblocks rooms.
- [Liveblocks Feeds API](https://apis.io/apis/liveblocks/liveblocks-feeds-api/) — Server-side REST operations for creating, updating and deleting Liveblocks room feeds and their messages.
- [Liveblocks Groups API](https://apis.io/apis/liveblocks/liveblocks-groups-api/) — Server-side REST operations for creating and managing user groups used in Liveblocks room permissions and mentions.
- [Liveblocks Management API](https://apis.io/apis/liveblocks/liveblocks-management-api/) — Server-side REST operations for managing Liveblocks projects, public and secret API keys, and webhook endpoints, secrets and headers.
- [Liveblocks Notifications API](https://apis.io/apis/liveblocks/liveblocks-notifications-api/) — Server-side REST operations for managing Liveblocks inbox notifications and user notification settings.
- [Liveblocks Room API](https://apis.io/apis/liveblocks/liveblocks-room-api/) — Server-side REST operations for creating, listing, updating and deleting Liveblocks rooms, reading active users, setting ephemeral presence and broadcasting…
- [Liveblocks Version History API](https://apis.io/apis/liveblocks/liveblocks-version-history-api/) — Server-side REST operations for listing, creating, retrieving and deleting version history snapshots of Liveblocks room documents.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Liveblocks Webhooks](https://apis.io/asyncapis/liveblocks/liveblocks-webhooks/)
- [Review](https://apis.io/asyncapis/liveblocks/review/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Liveblocks Agentic Access](https://apis.io/agentic-access/liveblocks/liveblocks-agentic-access/)

#### JSON Schema (54)

The data models the API reads and writes.

- [AddGroupMembersRequestBody](https://apis.io/schemas/liveblocks/liveblocks-add-group-members-request-body/)
- [AiCopilot](https://apis.io/schemas/liveblocks/liveblocks-ai-copilot/)
- [AttachmentWithUrl](https://apis.io/schemas/liveblocks/liveblocks-attachment-with-url/)
- [AuthorizeUserRequestBody](https://apis.io/schemas/liveblocks/liveblocks-authorize-user-request-body/)
- [AuthorizeUserResponse](https://apis.io/schemas/liveblocks/liveblocks-authorize-user-response/)
- [Comment](https://apis.io/schemas/liveblocks/liveblocks-comment/)
- [CompleteStorageFileMultipartUploadRequestBody](https://apis.io/schemas/liveblocks/liveblocks-complete-storage-file-multipart-upload-request-body/)
- [CreateAiCopilotRequestBody](https://apis.io/schemas/liveblocks/liveblocks-create-ai-copilot-request-body/)
- [CreateFeedMessageRequestBody](https://apis.io/schemas/liveblocks/liveblocks-create-feed-message-request-body/)
- [CreateFeedRequestBody](https://apis.io/schemas/liveblocks/liveblocks-create-feed-request-body/)
- [CreateGroupRequestBody](https://apis.io/schemas/liveblocks/liveblocks-create-group-request-body/)
- [CreateManagementWebhookRequestBody](https://apis.io/schemas/liveblocks/liveblocks-create-management-webhook-request-body/)
- [CreateRoomRequestBody](https://apis.io/schemas/liveblocks/liveblocks-create-room-request-body/)
- [CreateThreadRequestBody](https://apis.io/schemas/liveblocks/liveblocks-create-thread-request-body/)
- [CreateVersionHistorySnapshotResponse](https://apis.io/schemas/liveblocks/liveblocks-create-version-history-snapshot-response/)
- [Feed](https://apis.io/schemas/liveblocks/liveblocks-feed/)
- [FeedMessage](https://apis.io/schemas/liveblocks/liveblocks-feed-message/)
- [GetAiCopilotsResponse](https://apis.io/schemas/liveblocks/liveblocks-get-ai-copilots-response/)
- [GetFeedMessagesResponse](https://apis.io/schemas/liveblocks/liveblocks-get-feed-messages-response/)
- [GetFeedsResponse](https://apis.io/schemas/liveblocks/liveblocks-get-feeds-response/)
- [GetGroupsResponse](https://apis.io/schemas/liveblocks/liveblocks-get-groups-response/)
- [GetInboxNotificationsResponse](https://apis.io/schemas/liveblocks/liveblocks-get-inbox-notifications-response/)
- [GetKnowledgeSourcesResponse](https://apis.io/schemas/liveblocks/liveblocks-get-knowledge-sources-response/)
- [GetManagementProjectsResponse](https://apis.io/schemas/liveblocks/liveblocks-get-management-projects-response/)
- [GetManagementWebhooksResponse](https://apis.io/schemas/liveblocks/liveblocks-get-management-webhooks-response/)
- …and 29 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Liveblocks Context](https://apis.io/jsonld/liveblocks/liveblocks-context/)

#### Collections (10)

Postman and Open Collection request collections.

- [Liveblocks REST API](https://apis.io/collections/liveblocks/open-liveblocks/)
- [Liveblocks REST Active Users API](https://apis.io/collections/liveblocks/open-liveblocks-active-users-api/)
- [Liveblocks REST Active Users Comments API](https://apis.io/collections/liveblocks/open-liveblocks-comments-api/)
- [Liveblocks REST Active Users Events API](https://apis.io/collections/liveblocks/open-liveblocks-events-api/)
- [Liveblocks REST Active Users Reactions API](https://apis.io/collections/liveblocks/open-liveblocks-reactions-api/)
- [Liveblocks REST Active Users Rooms API](https://apis.io/collections/liveblocks/open-liveblocks-rooms-api/)
- [Liveblocks REST Active Users Storage API](https://apis.io/collections/liveblocks/open-liveblocks-storage-api/)
- [Liveblocks REST Active Users Threads API](https://apis.io/collections/liveblocks/open-liveblocks-threads-api/)
- [Liveblocks REST Active Users Versions API](https://apis.io/collections/liveblocks/open-liveblocks-versions-api/)
- [Liveblocks REST Active Users Yjs API](https://apis.io/collections/liveblocks/open-liveblocks-yjs-api/)

#### Overlays (20)

OpenAPI overlays, including conversational phrasing for each operation.

- [Liveblocks Ai Api Certification Overlay](https://apis.io/overlays/liveblocks/liveblocks-ai-api-certification-overlay/)
- [Liveblocks Ai Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-ai-api-phrasing-overlay/)
- [Liveblocks Auth Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-auth-api-phrasing-overlay/)
- [Liveblocks Comments Api Mcp Overlay](https://apis.io/overlays/liveblocks/liveblocks-comments-api-mcp-overlay/)
- [Liveblocks Comments Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-comments-api-phrasing-overlay/)
- [Liveblocks Feeds Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-feeds-api-phrasing-overlay/)
- [Liveblocks Groups Api Certification Overlay](https://apis.io/overlays/liveblocks/liveblocks-groups-api-certification-overlay/)
- [Liveblocks Groups Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-groups-api-phrasing-overlay/)
- [Liveblocks Management Api Certification Overlay](https://apis.io/overlays/liveblocks/liveblocks-management-api-certification-overlay/)
- [Liveblocks Management Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-management-api-phrasing-overlay/)
- [Liveblocks Notifications Api Mcp Overlay](https://apis.io/overlays/liveblocks/liveblocks-notifications-api-mcp-overlay/)
- [Liveblocks Notifications Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-notifications-api-phrasing-overlay/)
- [Liveblocks Room Api Certification Overlay](https://apis.io/overlays/liveblocks/liveblocks-room-api-certification-overlay/)
- [Liveblocks Room Api Mcp Overlay](https://apis.io/overlays/liveblocks/liveblocks-room-api-mcp-overlay/)
- [Liveblocks Room Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-room-api-phrasing-overlay/)
- [Liveblocks Storage Api Mcp Overlay](https://apis.io/overlays/liveblocks/liveblocks-storage-api-mcp-overlay/)
- [Liveblocks Storage Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-storage-api-phrasing-overlay/)
- [Liveblocks Version History Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-version-history-api-phrasing-overlay/)
- [Liveblocks Yjs Api Mcp Overlay](https://apis.io/overlays/liveblocks/liveblocks-yjs-api-mcp-overlay/)
- [Liveblocks Yjs Api Phrasing Overlay](https://apis.io/overlays/liveblocks/liveblocks-yjs-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Liveblocks API Rules](https://apis.io/rules/liveblocks/liveblocks-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Liveblocks Authentication](https://apis.io/security/liveblocks/liveblocks-authentication/)
- [Liveblocks Domain Security](https://apis.io/security/liveblocks/liveblocks-domain-security/)
- [Liveblocks Trust Center](https://apis.io/security/liveblocks/liveblocks-trust-center/)
- [Liveblocks Vulnerability Disclosure](https://apis.io/security/liveblocks/liveblocks-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Liveblocks Plans Pricing](https://apis.io/plans/liveblocks/liveblocks-plans-pricing/)
- [Liveblocks Price Estimates](https://apis.io/plans/liveblocks/liveblocks-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Liveblocks Rate Limits](https://apis.io/rate-limits/liveblocks/liveblocks-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Liveblocks Finops](https://apis.io/finops/liveblocks/liveblocks-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://liveblocks.io)
- [Documentation](https://liveblocks.io/docs)
- [Getting started](https://liveblocks.io/docs/get-started)
- [API reference](https://liveblocks.io/docs/api-reference)
- [Pricing](https://liveblocks.io/pricing)
- [Support](https://liveblocks.io/contact/support)
- [Changelog](https://liveblocks.io/changelog)
- [Blog](https://liveblocks.io/blog)
- [Security](https://liveblocks.io/security)
- [Compliance](https://liveblocks.safebase.us/)
- [Terms of service](https://liveblocks.io/terms)
- [Privacy policy](https://liveblocks.io/privacy)
- [GitHub](https://github.com/liveblocks)
- [Status](https://status.liveblocks.io)

## API Evangelist rating

**Kin Score 67.1** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 69.4 |
| Contract governance | 13.6 |
| Operational transparency | 54.8 |
| Developer ergonomics | 50.0 |
| Access clarity | 93.6 |

**Agent readiness 31.7** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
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
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 30.4** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/liveblocks/](https://apis.io/providers/liveblocks/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Liveblocks: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/liveblocks/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
