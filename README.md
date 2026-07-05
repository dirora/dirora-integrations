<div align="center">

# Dirora Integrations & Apps

**Official and community integrations for [Dirora](https://dirora.com) — the modern, multi-language commerce platform.**

Accounting · Marketplaces · Payments · Analytics

[![Website](https://img.shields.io/badge/website-dirora.com-2563eb)](https://dirora.com)
[![API](https://img.shields.io/badge/built%20on-Dirora%20API-8b5cf6)](https://github.com/dirora/dirora-api)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](./CONTRIBUTING.md)
[![License](https://img.shields.io/badge/license-MIT-black)](./LICENSE)

</div>

---

## What is this?

Every integration here is a real, installable app for [Dirora](https://dirora.com)
stores — the same connectors we ship first-party. They're **pure-API**: built
entirely on the public [Dirora API](https://github.com/dirora/dirora-api) and
webhooks, with no private back-channels. Read them, fork them, or use them as the
starting point for your own marketplace app.

## Integration catalog

| Category | Integration | What it does |
|----------|-------------|--------------|
| 🧾 **Accounting** | Xero · QuickBooks · FreeAgent | Sync orders, invoices & payouts to the ledger |
| 🛒 **Marketplaces** | Amazon · eBay · Etsy · TikTok Shop | List products & pull orders from external channels |
| 💳 **Payments** | PayPal | Accept payments through additional providers |
| 📊 **Analytics** | GA4 · Meta Pixel · Hotjar · Microsoft Clarity | Drop storefront tracking with no code |

> Installable in one click from the **App Marketplace** inside any Dirora store —
> or build your own and publish it there.

## How Dirora integrations work

- **Pure-API** — an integration talks to `https://api.dirora.com` with a per-install
  OAuth token scoped to the store that installed it.
- **Config renders in Admin** — you ship a `config_schema`; Dirora renders the
  merchant-facing settings form inline. No separate dashboard required.
- **Webhooks** — subscribe to store events and react in real time. Payloads are
  **provider-neutral** (`provider` + `external_id`), so your code isn't coupled to any vendor.
- **Storefront apps** (analytics et al.) inject on the storefront via the theme
  layer — no merchant code changes.

## Build your own

```bash
# Scaffold a new app (requires the Dirora CLI)
npx @dirora/cli app create my-app
cd my-app

# Develop against your test store
export DIRORA_API_KEY=...        # Admin → Developers
npm run dev

# Publish to the App Marketplace when ready
npx @dirora/cli app publish
```

Each app in this repo follows the same layout:

```
my-app/
├── dirora-app.json      # manifest: name, scopes, config_schema, webhooks
├── src/                 # your handler code
├── demo/                # a runnable local demo
└── README.md            # what it does + setup
```

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the app manifest reference,
required scopes, and the marketplace review checklist.

## Why build on Dirora?

- 🌍 **Reach** — publish once, install across thousands of multi-language stores.
- 🧩 **Low friction** — no infra to run; merchants install and configure in Admin.
- 🔌 **Clean surface** — a documented, provider-neutral REST API + webhooks.
- 💸 **Monetise** — list free or paid apps in the marketplace.

## Get started

- 🚀 **Create a free store:** <https://dirora.com>
- 📚 **API & webhooks:** [`dirora-api`](https://github.com/dirora/dirora-api)
- 🛠️ **Build an app:** the [`CONTRIBUTING.md`](./CONTRIBUTING.md) guide
- 💬 **Help:** open an issue or email `support@dirora.com`

## Contributing

Community integrations are welcome — open a PR. By contributing you agree your
integration is released under the repository's MIT license.

## License

MIT — see [`LICENSE`](./LICENSE). Individual apps may note additional third-party
terms for the services they connect to.
