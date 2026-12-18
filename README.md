<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
<img src="banner.svg" alt="Joshua Vivo, software engineer, Shadow Vivo LLC. I take over live software and harden the risky parts." width="100%">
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

I'm a software engineer in Connecticut and I run [Shadow Vivo LLC](https://shadowvivo.com). People bring me a web app that already has real users and real money moving through it, and I keep it running while I harden the risky parts.

Fixed-price Postgres and payments reliability review: [shadowvivo.com/reliability-review](https://shadowvivo.com/reliability-review/) · [josh@shadowvivo.com](mailto:josh@shadowvivo.com)

**Track record**
- Top Rated Plus · 100% Job Success · 5.0 on all 4 rated client reviews ([Upwork](https://www.upwork.com/freelancers/joshuav68)); one client hired me five times in a row, from a live-app takeover to retainer work after launch
- Nine pull requests merged upstream: three in [postgres.js](https://github.com/porsager/postgres/pull/1345), two in [pgqueuer](https://github.com/janbjorge/pgqueuer/pull/1165), one in [graphile/worker](https://github.com/graphile/worker/pull/668) and three in [python-social-auth](https://github.com/python-social-auth/social-core/pull/2334)
- Two packages on npm: [exactly-once-webhooks](https://www.npmjs.com/package/exactly-once-webhooks) (payments library, published with provenance) and [pg-fault-proxy](https://www.npmjs.com/package/pg-fault-proxy) (Postgres fault-testing proxy)

## What I do

**Takeovers**<br>
Inherit a production app with real users and payments. Keep it up, then own it end to end: frontend, backend, data and deploys.

**Hardening**<br>
Fix what hurts most when it breaks: payment ledgers, credential rotation, access control and personal data.

**Agent tooling**<br>
Build agents that keep a human in the loop for anything that changes something.

## How I work

<table>
<tr><td><code>money</code></td><td>Append-only. A correction is a reversal row, never an edit.</td></tr>
<tr><td><code>shipping</code></td><td>Nothing is "live" until the running site proves it.</td></tr>
<tr><td><code>bugs</code></td><td>Reproduce it, find the cause, change one thing.</td></tr>
<tr><td><code>agents</code></td><td>Reads and drafts are free. Writes wait for a human yes.</td></tr>
<tr><td><code>secrets</code></td><td>Rotate all of them, then confirm every old one is dead.</td></tr>
</table>

## Featured

**[exactly-once-webhooks](https://github.com/joshuavivo/exactly-once-webhooks)** — process a payment webhook once, even when the provider delivers it twice or two copies race. On npm, published with provenance: `npm install exactly-once-webhooks`. Postgres, Redis and in-memory stores all held to one shared contract test, no runtime dependencies, the double-credit race proven by a test. Its [DESIGN.md](https://github.com/joshuavivo/exactly-once-webhooks/blob/main/DESIGN.md#alternatives-and-why-this-design-doesnt-use-them) says why it doesn't use check-then-insert, advisory locks or SERIALIZABLE retries.

**Start here:** its [payment-path example](https://github.com/joshuavivo/exactly-once-webhooks/tree/main/examples/payment-path) is the whole path in one place: signature check → exactly once → an append-only ledger row in the same Postgres transaction → dead letter, with a test for each step. `node examples/payment-path/demo.ts` runs it.

**[pg-fault-proxy](https://github.com/joshuavivo/pg-fault-proxy)** — a proxy that sits between a test and Postgres and breaks the connection on purpose: refuse it, go silent, cut it, delay it, stall it after a set number of bytes, or act on a chosen protocol message. On npm since December 2026: `npm install --save-dev pg-fault-proxy`. No runtime dependencies, tested on macOS and on Linux CI; its README lists its limits.

## More samples

<table>
<tr><td><a href="https://github.com/joshuavivo/ai-built-app-teardown">ai-built-app-teardown</a></td><td>A fictional AI-built app, audited: nine vulnerabilities, each with an exploit test that proves it and a fix that closes it.</td></tr>
<tr><td><a href="https://github.com/joshuavivo/agent-permission-gate">agent-permission-gate</a></td><td>A gate between an AI agent and its tools: reads run, writes wait for a person, and an agent that obeys injected text still can't approve one (tested; see Limits).</td></tr>
<tr><td><a href="https://github.com/joshuavivo/crew-demo">crew-demo</a></td><td>A small multi-agent demo on a fictional company: a lead agent plans, three specialists follow written skills, and nothing is sent until an approval step passes. It runs on a scripted model by default; its README says so.</td></tr>
<tr><td><a href="https://github.com/joshuavivo/append-only-ledger">append-only-ledger</a></td><td>A payments ledger where rows are never edited: database triggers block updates and deletes, corrections are reversal rows, and a hash chain catches tampering.</td></tr>
<tr><td><a href="https://github.com/joshuavivo/webhook-crm-alert">webhook-crm-alert</a></td><td>Payment webhook → CRM → chat alert, built for the failure cases: bad signatures, duplicates, retries and a dead-letter record.</td></tr>
</table>

I built these this fall to show how I work: written with AI coding tools, held to tests and CI, and each one documents its own limits (in a `DESIGN.md` or a Limits section). The merged PRs above are in other people's projects.

## Work in other projects

**Run them yourself:** each of the five postgres.js and pgqueuer pull requests below has a script in [postgres-repro-cases](https://github.com/joshuavivo/postgres-repro-cases). Run it on the version before the change and again on the version after. You need your own Postgres server.

- **[porsager/postgres #1345](https://github.com/porsager/postgres/pull/1345)** (merged): a `sql.begin` or `sql.reserve` still waiting for a connection can now be cancelled.
- **[janbjorge/pgqueuer #1165](https://github.com/janbjorge/pgqueuer/pull/1165)** (merged): the queue manager now retries a lost health probe before failing the listener.
- **[porsager/postgres #1359](https://github.com/porsager/postgres/pull/1359)** (merged Nov 29, in 4.2.0): `unlisten()` no longer rejects with a raw connect error while the listener connection is down. The maintainer followed it with a broader fix that replaced my one-line change in the same release; my test for refused connections is in 4.2.0.
- **[janbjorge/pgqueuer #1225](https://github.com/janbjorge/pgqueuer/pull/1225)** (merged Nov 30): adds a lock around adding and removing listeners in the psycopg driver, which closes my issue [#1224](https://github.com/janbjorge/pgqueuer/issues/1224).
- **[porsager/postgres #1386](https://github.com/porsager/postgres/pull/1386)** (merged Dec 8, in 4.3.0): `sql.batch` now throws a clear error for a `sql.file` query, a nested batch, or the same query listed twice, instead of a misleading syntax error or a batch that never settles.
- **[graphile/worker #668](https://github.com/graphile/worker/pull/668)** (merged Dec 12, not yet in a release): stopping a runner while its `LISTEN` was in flight could release the same client twice and crash the process. The diagnosis and the one-line fix are the issue reporter's; my pull request added the tests (the new one fails on the old code every run and passes with the fix).
- **[python-social-auth/social-core #2334](https://github.com/python-social-auth/social-core/pull/2334)** (merged Dec 9, in 7.4.0): the OpenID callback state now expires. Its docs page is [social-docs #667](https://github.com/python-social-auth/social-docs/pull/667) (merged Dec 9).
- **[python-social-auth/social-docs #680](https://github.com/python-social-auth/social-docs/pull/680)** (merged Dec 16): the pipeline docs now say that a partial pipeline stores the data of the request that paused it.
- **[python-social-auth/social-core #2377](https://github.com/python-social-auth/social-core/pull/2377)** (merged Dec 18, not yet in a release): the Fence backend now honours its `OIDC_ENDPOINT` setting; before, the setting never moved the authorization, token or discovery URLs.
- **Bug report on [psycopg/psycopg #1467](https://github.com/psycopg/psycopg/pull/1467)** (someone else's pull request, merged Dec 4): testing this pool fix, I found that a cancellation while `check()` closed an expired connection still lost the connections not checked yet. The author fixed it with a test, and that commit, [7719a0d5](https://github.com/psycopg/psycopg/commit/7719a0d5), says "Reported by @joshuavivo in #1467."
- **Credited:** a merged [agenda](https://github.com/agenda/agenda/pull/1827) fix credits the issue reporter and me for the diagnosis and the compare-and-set idea (mine came from my reproduction on [#1824](https://github.com/agenda/agenda/issues/1824)).
- **Tested on a real Postgres before merge (other people's pull requests):** postgres.js [#1331](https://github.com/porsager/postgres/pull/1331), [#1336](https://github.com/porsager/postgres/pull/1336) and [#1352](https://github.com/porsager/postgres/pull/1352); psycopg pool fixes [#1481](https://github.com/psycopg/psycopg/pull/1481), [#1488](https://github.com/psycopg/psycopg/pull/1488) and [#1507](https://github.com/psycopg/psycopg/pull/1507). On #1331 my check led to a third test; #1507 was reworked after my tests, so I tested an earlier version.

I run these upstream checks with Claude, and each of my comments says so.

## About this profile

Client work stays private, so the public history here starts in November 2026. The samples above show how I build: I design and direct them, AI coding tools (mainly Claude) write much of the code fast, and tests, CI and review hold it to the design.

Proof you can check: the live site I run, [shadowvivo.com](https://shadowvivo.com); a working demo of the support portal I built, [shadowvivo.com/support-demo](https://shadowvivo.com/support-demo/); and live AI demos you can try without signing up, [app.shadowvivo.com/ai](https://app.shadowvivo.com/ai): an agent that calls tools, cited answers from a small document set, and a draft-critique-refine chain. Client reviews: [my Upwork profile](https://www.upwork.com/freelancers/joshuav68).

<p align="center">
<a href="https://shadowvivo.com"><img alt="shadowvivo.com" src="https://img.shields.io/badge/shadowvivo.com-1f8a70?style=for-the-badge"></a>
<a href="https://www.linkedin.com/in/joshuavivo/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/LinkedIn-21262d?style=for-the-badge"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-f6f4ef?style=for-the-badge"></picture></a>
<a href="https://x.com/JvivoEng"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/X-21262d?style=for-the-badge"><img alt="X" src="https://img.shields.io/badge/X-f6f4ef?style=for-the-badge"></picture></a>
<a href="mailto:josh@shadowvivo.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/josh@shadowvivo.com-21262d?style=for-the-badge"><img alt="Email" src="https://img.shields.io/badge/josh@shadowvivo.com-f6f4ef?style=for-the-badge"></picture></a>
</p>
