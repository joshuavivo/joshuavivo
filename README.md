<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
<img src="banner.svg" alt="Joshua Vivo, founder, Shadow Vivo LLC. I take over live software and harden the risky parts. Payments, auth, data and AI agents." width="100%">
</picture>
</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/TypeScript-21262d?style=for-the-badge&logo=typescript&logoColor=3fb68b"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-f6f4ef?style=for-the-badge&logo=typescript&logoColor=1f8a70"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/React-21262d?style=for-the-badge&logo=react&logoColor=3fb68b"><img alt="React" src="https://img.shields.io/badge/React-f6f4ef?style=for-the-badge&logo=react&logoColor=1f8a70"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Node.js-21262d?style=for-the-badge&logo=nodedotjs&logoColor=3fb68b"><img alt="Node.js" src="https://img.shields.io/badge/Node.js-f6f4ef?style=for-the-badge&logo=nodedotjs&logoColor=1f8a70"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Postgres-21262d?style=for-the-badge&logo=postgresql&logoColor=3fb68b"><img alt="Postgres" src="https://img.shields.io/badge/Postgres-f6f4ef?style=for-the-badge&logo=postgresql&logoColor=1f8a70"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Python-21262d?style=for-the-badge&logo=python&logoColor=3fb68b"><img alt="Python" src="https://img.shields.io/badge/Python-f6f4ef?style=for-the-badge&logo=python&logoColor=1f8a70"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Cloudflare-21262d?style=for-the-badge&logo=cloudflare&logoColor=3fb68b"><img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-f6f4ef?style=for-the-badge&logo=cloudflare&logoColor=1f8a70"></picture>
</p>

**I take over web apps that already have real users and real money in them, keep them running, and fix the risky parts.** I also build AI agents that ask a person before they run a tool that changes something.

[Shadow Vivo LLC](https://shadowvivo.com), Connecticut · [josh@shadowvivo.com](mailto:josh@shadowvivo.com) · [Fixed-price payments and Postgres review](https://shadowvivo.com/reliability-review/)

- **Top Rated Plus on Upwork:** 100% Job Success, 5.0 on all 4 rated client reviews ([profile](https://www.upwork.com/freelancers/joshuav68))
- **Nine pull requests merged** in other people's projects ([list](#work-in-other-projects))
- **Two packages on npm:** [exactly-once-webhooks](https://www.npmjs.com/package/exactly-once-webhooks) and [pg-fault-proxy](https://www.npmjs.com/package/pg-fault-proxy)

## See it work

<a href="https://github.com/joshuavivo/approval-desk"><img alt="approval-desk: a refund request outside the return window is denied, then one inside it is approved" src="https://raw.githubusercontent.com/joshuavivo/approval-desk/main/docs/demo.gif" width="100%"></a>

*[approval-desk](https://github.com/joshuavivo/approval-desk): an AI agent answers a made-up shop's support inbox. A person signs every refund and reply. The recording is edited: the wait for the model is cut and captions are added.*

## Projects

Each one opens with a short recording.

| Payments and data | |
|---|---|
| [reliability-review-sample](https://github.com/joshuavivo/reliability-review-sample) | What a client gets from my review, on a made-up shop: a customer charged twice, and how |
| [exactly-once-webhooks](https://github.com/joshuavivo/exactly-once-webhooks) | A payment webhook arrives five times. The customer is credited once. |
| [pg-fault-proxy](https://github.com/joshuavivo/pg-fault-proxy) | Breaks the database connection on purpose, so a test can show what your app does |
| [append-only-ledger](https://github.com/joshuavivo/append-only-ledger) | Payment records the database refuses to edit or delete. Mistakes are reversed. |
| [webhook-crm-alert](https://github.com/joshuavivo/webhook-crm-alert) | Gets a payment to the CRM and the team chat, and picks up where it stopped if one was down |

| AI and security | |
|---|---|
| [agent-permission-gate](https://github.com/joshuavivo/agent-permission-gate) | A file says "already approved". The agent still has to ask a person. |
| [crew-demo](https://github.com/joshuavivo/crew-demo) | A small team of agents that plans, checks its work and asks first (scripted model) |
| [ai-built-app-teardown](https://github.com/joshuavivo/ai-built-app-teardown) | Nine planted holes in a made-up app, each one proven and fixed |

## Work in other projects

Nine merged pull requests, code and docs, counting a fix and its docs page as one. Several have a before and after you can run in [postgres-repro-cases](https://github.com/joshuavivo/postgres-repro-cases).

<details>
<summary><b>See the list</b></summary>

Merged:
- **postgres.js** [#1345](https://github.com/porsager/postgres/pull/1345) (cancel a waiting `sql.begin`/`sql.reserve`), [#1359](https://github.com/porsager/postgres/pull/1359) (`unlisten()` while disconnected; the maintainer's broader fix replaced my change, my test is in 4.2.0), [#1386](https://github.com/porsager/postgres/pull/1386) (clear `sql.batch` errors, in 4.3.0)
- **pgqueuer** [#1165](https://github.com/janbjorge/pgqueuer/pull/1165) (retry a lost health probe), [#1225](https://github.com/janbjorge/pgqueuer/pull/1225) (a lock around listener changes, closing my issue #1224)
- **graphile/worker** [#668](https://github.com/graphile/worker/pull/668): a client released twice on shutdown. The diagnosis and fix are the issue reporter's; my pull request added the tests.
- **python-social-auth** [social-core #2334](https://github.com/python-social-auth/social-core/pull/2334) (OpenID state now expires, in 7.4.0, with its docs page [social-docs #667](https://github.com/python-social-auth/social-docs/pull/667)), [social-docs #680](https://github.com/python-social-auth/social-docs/pull/680) (partial pipeline docs), [social-core #2377](https://github.com/python-social-auth/social-core/pull/2377) (the Fence backend honours `OIDC_ENDPOINT`)

Credited: a bug I found in someone else's psycopg pull request, fixed in commit [7719a0d5](https://github.com/psycopg/psycopg/commit/7719a0d5) ("Reported by @joshuavivo in #1467"), and an [agenda](https://github.com/agenda/agenda/pull/1827) fix (someone else's pull request) that credits the issue reporter and me for the diagnosis and the compare-and-set idea. Each postgres.js and pgqueuer fix has a before/after script in [postgres-repro-cases](https://github.com/joshuavivo/postgres-repro-cases).

</details>

## About this profile

Client work stays private, so the public history here starts in November 2026. I design, direct and build this work with AI coding tools (mainly Claude). My comments on other projects say when Claude ran the checks.

Try it live: [shadowvivo.com](https://shadowvivo.com), the [support portal demo](https://shadowvivo.com/support-demo/) and [AI demos](https://app.shadowvivo.com/ai) with no signup.

<p align="center">
<a href="https://shadowvivo.com"><img alt="shadowvivo.com" src="https://img.shields.io/badge/shadowvivo.com-1f8a70?style=for-the-badge"></a>
<a href="https://www.linkedin.com/in/joshuavivo/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/LinkedIn-21262d?style=for-the-badge"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-f6f4ef?style=for-the-badge"></picture></a>
<a href="https://x.com/JvivoEng"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/X-21262d?style=for-the-badge"><img alt="X" src="https://img.shields.io/badge/X-f6f4ef?style=for-the-badge"></picture></a>
<a href="mailto:josh@shadowvivo.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/josh@shadowvivo.com-21262d?style=for-the-badge"><img alt="Email" src="https://img.shields.io/badge/josh@shadowvivo.com-f6f4ef?style=for-the-badge"></picture></a>
</p>
