<a href="https://shadowvivo.com"><img src="cards/banner.gif" alt="Joshua Vivo, founder, Shadow Vivo. AI that does the busywork. Software that survives launch. Websites made to win customers. The drawing shows a shop serving customers while its machinery is being repaired." width="100%"></a>

<p align="center">
<a href="https://app.shadowvivo.com/ai"><img src="cards/service-ai.gif" alt="AI agents: they do the work, you approve it." width="32%"></a>
<a href="https://shadowvivo.com/software"><img src="cards/service-takeovers.gif" alt="App takeovers: your developer left? I step in." width="32%"></a>
<a href="https://shadowvivo.com/websites"><img src="cards/service-websites.gif" alt="Websites: built to bring in customers." width="32%"></a>
</p>

- ⭐ **Top Rated Plus on Upwork:** 100% Job Success, 5.0 on all 4 rated client reviews ([profile](https://www.upwork.com/freelancers/joshuav68)). One client hired me five times in a row, from a live-app takeover to retainer work
- 🔧 **Nine pull requests merged** in other people's projects ([see them](#work-in-other-projects))
- 📦 **Two packages on npm:** [exactly-once-webhooks](https://www.npmjs.com/package/exactly-once-webhooks) and [pg-fault-proxy](https://www.npmjs.com/package/pg-fault-proxy)

**Need a hand?** [josh@shadowvivo.com](mailto:josh@shadowvivo.com) · [Try the AI demos](https://app.shadowvivo.com/ai) · [Fixed-price payments and Postgres review](https://shadowvivo.com/reliability-review/)

## AI that asks first

<a href="https://github.com/joshuavivo/approval-desk"><img alt="approval-desk: an AI agent answers a made-up shop's inbox. A refund outside the return window is denied, then one inside it is approved." src="https://raw.githubusercontent.com/joshuavivo/approval-desk/main/docs/demo.gif" width="100%"></a>

*[approval-desk](https://github.com/joshuavivo/approval-desk), running with a small local model on a made-up shop. The wait for the model is cut. Drawings and captions are added.*

<p align="center">
<a href="https://github.com/joshuavivo/crew-demo"><img src="cards/crew-demo.gif" alt="crew-demo: AI agents do the work. A scripted demo crew that asks before it sends." width="410"></a>
<a href="https://github.com/joshuavivo/agent-permission-gate"><img src="cards/agent-permission-gate.gif" alt="agent-permission-gate: It's already approved! Is it? A file says yes and the agent still has to ask a person." width="410"></a>
</p>

## Money handling, tested

Click a picture. Each project opens with a short recording.

<p align="center">
<a href="https://github.com/joshuavivo/reliability-review-sample"><img src="cards/reliability-review-sample.gif" alt="reliability-review-sample: One order, charged twice. What a client gets from my review, on a made-up shop." width="410"></a>
<a href="https://github.com/joshuavivo/exactly-once-webhooks"><img src="cards/exactly-once-webhooks.gif" alt="exactly-once-webhooks: One payment, sent five times. Five copies arrive and one does the work." width="410"></a>
<a href="https://github.com/joshuavivo/ai-built-app-teardown"><img src="cards/ai-built-app-teardown.gif" alt="ai-built-app-teardown: Looks finished, anyone can walk in. Nine planted holes, each proven and fixed." width="410"></a>
<a href="https://github.com/joshuavivo/pg-fault-proxy"><img src="cards/pg-fault-proxy.gif" alt="pg-fault-proxy: The connection dies mid-payment. Cuts the database line on purpose, to test your app." width="410"></a>
<a href="https://github.com/joshuavivo/append-only-ledger"><img src="cards/append-only-ledger.gif" alt="append-only-ledger: Try to erase a payment. Payment records that refuse edits and deletes." width="410"></a>
<a href="https://github.com/joshuavivo/webhook-crm-alert"><img src="cards/webhook-crm-alert.gif" alt="webhook-crm-alert: A customer pays while the chat app is down. The event is kept, so the alert can go out later." width="410"></a>
</p>

## Work in other projects

<p align="center">
<a href="https://github.com/joshuavivo/postgres-repro-cases"><img src="cards/postgres-repro-cases.gif" alt="postgres-repro-cases: Watch the old version break. Postgres library bugs I helped fix, before and after." width="410"></a>
</p>

Nine merged pull requests, code and docs, counting a fix and its docs page as one.

<details>
<summary><b>See all nine</b></summary>

Merged:
- **postgres.js** [#1345](https://github.com/porsager/postgres/pull/1345) (cancel a waiting `sql.begin`/`sql.reserve`), [#1359](https://github.com/porsager/postgres/pull/1359) (`unlisten()` while disconnected; the maintainer's broader fix replaced my change, my test is in 4.2.0), [#1386](https://github.com/porsager/postgres/pull/1386) (clear `sql.batch` errors, in 4.3.0)
- **pgqueuer** [#1165](https://github.com/janbjorge/pgqueuer/pull/1165) (retry a lost health probe), [#1225](https://github.com/janbjorge/pgqueuer/pull/1225) (a lock around listener changes, closing my issue #1224)
- **graphile/worker** [#668](https://github.com/graphile/worker/pull/668): a client released twice on shutdown. The diagnosis and fix are the issue reporter's; my pull request added the tests.
- **python-social-auth** [social-core #2334](https://github.com/python-social-auth/social-core/pull/2334) (OpenID state now expires, in 7.4.0, with its docs page [social-docs #667](https://github.com/python-social-auth/social-docs/pull/667)), [social-docs #680](https://github.com/python-social-auth/social-docs/pull/680) (partial pipeline docs), [social-core #2377](https://github.com/python-social-auth/social-core/pull/2377) (the Fence backend honours `OIDC_ENDPOINT`)

Credited: a bug I found in someone else's psycopg pull request, fixed in commit [7719a0d5](https://github.com/psycopg/psycopg/commit/7719a0d5) ("Reported by @joshuavivo in #1467"), and an [agenda](https://github.com/agenda/agenda/pull/1827) fix (someone else's pull request) that credits the issue reporter and me for the diagnosis and the compare-and-set idea. Each postgres.js and pgqueuer fix has a before/after script in [postgres-repro-cases](https://github.com/joshuavivo/postgres-repro-cases).

</details>

## About

Client work stays private, so the public history here starts in November 2026. I design, direct and build this work with AI coding tools (mainly Claude). My comments on other projects say when Claude ran the checks. The drawings are AI-generated.

**Stack:** TypeScript, React, Node.js, Postgres, Python, Cloudflare.

<p align="center">
<a href="https://shadowvivo.com"><img alt="shadowvivo.com" src="https://img.shields.io/badge/shadowvivo.com-5b2c83?style=for-the-badge"></a>
<a href="https://www.linkedin.com/in/joshuavivo/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/LinkedIn-21262d?style=for-the-badge"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-f6f4ef?style=for-the-badge"></picture></a>
<a href="https://x.com/JvivoEng"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/X-21262d?style=for-the-badge"><img alt="X" src="https://img.shields.io/badge/X-f6f4ef?style=for-the-badge"></picture></a>
<a href="mailto:josh@shadowvivo.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/josh@shadowvivo.com-21262d?style=for-the-badge"><img alt="Email" src="https://img.shields.io/badge/josh@shadowvivo.com-f6f4ef?style=for-the-badge"></picture></a>
</p>
