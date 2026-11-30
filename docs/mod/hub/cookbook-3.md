---
url: /mod/hub/cookbook-3.md
---

# Self-Hosting x hub

hub is the cloud sync and sharing service of [x-cmd](https://x-cmd.com). x-cmd ships a **self-hosting package**: deploy the x-hub backend + frontend to your own Cloudflare account, with all data staying inside your own CF account (D1 / R2 / KV).

::: info Advantages of Self-Hosting
- **The free tier is enough**: the Cloudflare free plan + the R2 free quota (10 GB storage) covers everyday use for individuals and small teams
- **Your data stays in your account**: every resource is created under your own CF account, visible and manageable from the dashboard at any time
:::

## 1. Prerequisites

::::ol
:::li Have a Cloudflare account
The free plan works. If you don't have one, register a Cloudflare account at [dash.cloudflare.com](https://dash.cloudflare.com).
:::

:::li Activate R2 storage (one-time, about 1 minute)
hub stores its files on R2, so a fresh account needs to activate it once — then you never think about it again:

1. Log in to [dash.cloudflare.com](https://dash.cloudflare.com), and in the left sidebar open **Storage & Databases → R2 Object Storage**
2. Follow the prompts to activate. — **The free quota includes 10 GB storage + 1 million Class A operations per month, more than enough for personal use**
:::
::::

## 2. Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip Want to review the script first, or have trouble downloading?
Grab the package for your platform (`vX.Y.Z_<os>_<arch>.tar.gz`) from [Releases](https://github.com/x-cmd-hub/x-hub/releases), extract it, and run `bash deploy.sh` — the rest of the flow is identical.
:::

## 3. Post-deploy Verification

```bash
# Backend health check (URL is printed when deployment finishes)
curl https://<worker-url>/ping
# should return {"ping":"pong"}

# Frontend: open the Pages URL printed at the end of deployment in a browser
```

If both checks pass, the deployment is complete — read the remaining sections as needed.

## Can't Open a Browser to Log In? (Containers / Servers)

A normal deployment opens your browser to log in to Cloudflare and authorize; containers / VMs / servers have no browser, so switch to an **API token** instead.

::::ol
:::li Open the token management page
Log in to [dash.cloudflare.com](https://dash.cloudflare.com) → left sidebar **Manage Account → Account API Tokens** → **Create Token** in the top-right corner.
:::

:::li Create a custom token
Skip the template list at the top, scroll down to **Create Custom Token → Get started**, and give the token a name (e.g. `x-hub-deploy`).
:::

:::li Set permissions
Quick way: pick **Read/Write all resources** (full read/write). The token is temporary — delete it once the deployment is done (see the note below).
:::

:::li Generate and use the token
After creating the token, copy the API token (it is shown only once). Then, in the container / VM:

```bash
export CLOUDFLARE_API_TOKEN=<your-token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details Advanced: least-privilege permissions
Prefer not to grant full access? In the Permissions section, add each row from this table (the last one is only needed with a custom domain):

| # | Scope | Resource | Action |
|---|-------|----------|--------|
| 1 | Account | Workers Scripts | Edit |
| 2 | Account | Workers KV Storage | Edit |
| 3 | Account | Workers R2 Storage | Edit |
| 4 | Account | D1 | Edit |
| 5 | Account | Pages | Edit |
| 6 (optional) | Zone | Workers Routes | Edit |

Missing any row causes a permission error at the matching step (no D1, for example, means no database).
:::

::: warning
A leaked token is equivalent to leaked account permissions. Roll or delete it from the token management page once you're done.
:::

## 4. Custom Configuration

Before deploying, edit `deploy.conf` inside the package (then re-run `bash deploy.sh` to apply):

| Option | Default | Description |
|--------|---------|-------------|
| `WORKER_NAME` | `hub` | Backend Worker service name (lowercase letters/digits/hyphens) |
| `SHARE_DOMAIN` | empty | Root domain hosted on Cloudflare; leave empty = prompted during deployment |
| `PAGES_PROJECT` | empty | Frontend Pages project name; leave empty = prompted during deployment (default `x-hub-web`) |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | Monthly traffic limit per user (1 GB) |
| `R2_BUCKET` | `x-hub-files` | R2 bucket name (an existing bucket with the same name is reused) |
| `D1_NAME` | `x-hub-db` | D1 database name (an existing database with the same name is reused) |

### About the domain (SHARE_DOMAIN)

**Why configure a domain**: the only feature it affects is **subdomain sharing** — once configured, every user gets a personal share page at `username.your-domain` (e.g. `alice.example.com`). This requires binding a `*.domain` wildcard route to the Worker, which only works with a domain hosted on Cloudflare; `workers.dev` doesn't support it. A custom domain also gives cleaner addresses (`api.domain` / `hub.domain`) and removes the dependence on public domains like `workers.dev` / `pages.dev` (which are blocked in some networks).

**Without a domain**: everything works. The backend runs on `<worker>.workers.dev` and the frontend on `<project>.pages.dev`; sync, files, path sharing via `/s/:id`, and all other core features work fine — only subdomain sharing is unavailable. If you buy a domain later, host it on Cloudflare, set `SHARE_DOMAIN`, and re-run `bash deploy.sh` to enable it.

**With a domain**: first host the domain on Cloudflare (dashboard → Add a Site, and follow the prompts to point the registrar's nameservers to the ones CF assigns), then set `SHARE_DOMAIN` to the root domain — the deploy script configures the wildcard route and subdomain addresses automatically.

## 5. Upgrading

Download the new package from [Releases](https://github.com/x-cmd-hub/x-hub/releases), extract it, and re-run the deploy in the new directory:

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # when the existing Worker is detected, pick "update code" — all data is preserved
```

It's fine if the new directory has no old config: the script automatically finds the existing deployment in your account and reuses all resources.

## 6. FAQ

:::details CORS errors on the frontend {open}
Check that `ALLOWED_ORIGINS` in the deployment directory's `wrangler.toml` includes the frontend domain; add it if missing and re-run `bash deploy.sh`.
:::

:::details Email verification link returns 404 {open}
Run `grep FRONT_END_URL wrangler.toml`; the value should be `https://<pages-project>.pages.dev` (the frontend address, not the API address). Fix it if wrong and re-run `bash deploy.sh`.
:::

:::details R2 error 10042 / enable R2 {open}
R2 isn't activated on your CF account yet: dashboard → R2 Object Storage → activate it, then re-run the deploy script.
:::

## Support & Feedback

- Report issues: [Issues](https://github.com/x-cmd-hub/x-hub/issues)
- More docs in `deploy/docs/` and `docs/` inside the deployment package
