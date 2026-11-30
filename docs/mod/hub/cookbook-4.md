---
url: /mod/hub/cookbook-4.md
---

# x-cmd hub

Upload anything and get a direct link in seconds. Works over Web, CLI, and API, and can be deployed to your own Cloudflare account in one click.

## Filling a Missing Link in the Developer Workflow

> **Between Git's "permanent archive" and S3's "mass storage" lies an overlooked gap.**
>
> Source code and container images are kept in perfect order, while "ephemeral" content — build artifacts, test reports, throwaway demo packages — is left homeless.
>
> The status quo is full of compromises: setting up S3 IAM policies just to share a 10KB log is **over-engineering**; committing build outputs to Git is an **operational disaster**; and relying on personal cloud drives or IM tools is a **dead end for automation**.
>
> **x-cmd hub fills in this missing piece.** It is an instant distribution space designed for developers, combining the reliability of cloud storage with the speed of a local CLI.

## Four Core Scenarios: From "Good Enough" to "Professional"

::::ul
:::li 01. Delivery: Stay Professional, Skip the "Download Friction"
**The pain:** Sending a package to a client. Email attachments are too large, and third-party cloud-drive links greet the recipient with walls of ads, cookie banners, or even a forced login.

**The fix:** `x hub put app.zip --public`. What you hand the client is a clean direct link **on your own domain** — no wrapping clutter, download on click. Password protection and auto-expiry are supported, keeping the delivery process genuinely professional.
:::

:::li 02. Demos: Show, Don't Just Send
**The pain:** Sending a project ZIP means the recipient has to go through "download → unzip → hunt for the entry file → preview locally". Every extra step costs 20% of your value delivery.

**The fix:** Upload the ZIP and it instantly becomes a live static site. x-cmd hub auto-extracts it and detects `index.html`. One click on the link and the recipient sees a working page — the fastest path from prototype to demo.
:::

:::li 03. Collaboration: Make Markdown Actually Serve "Reading"
**The pain:** Sending `.md` files over email or Slack means the recipient either sees raw markup soup or has to download the file and open it in a dedicated editor.

**The fix:** Upload the note and it instantly renders as a polished read-only page, with Mermaid diagrams and relative-link rewriting. What gets shared is a **navigable, interactive lightweight document**, not a blob of raw text.
:::

:::li 04. Monitoring: Make Automation Output "Observable"
**The pain:** Test reports and HTML coverage results from CI/CD runs usually sit on the build machine. Even a quick look means figuring out how to fish them out.

**The fix:** Add one `x hub put` at the end of the script. Reports upload automatically with a permanent link, and the web console shows access records in real time — whether anyone actually looked, and how many times — closing the feedback loop for real.
:::
::::

## Dual Engines: Efficiency and Control

::::ul
:::li 💻 The Terminal Perspective (The Efficiency)
`x-cmd hub` is deeply integrated into the `x-cmd` toolkit, delivering a fast operating experience:

```bash
# Get a share link in seconds
$ x hub share --file <file_path>

# Upload a file from the client
$ x hub put <file_path>

# Read a remote text file directly, no download needed
$ x hub cat path/to/log.txt
```
:::

:::li 🌐 The Web Perspective (The Control Plane)
An intuitive graphical console gives a global view of your cloud assets:

- **Asset dashboard**: manage every uploaded file on one screen, instead of digging through terminal history for URLs
- **Content preview**: preview rendered Markdown online
- **Traffic stats**: real-time insight into clicks and bandwidth consumption per link
:::
::::

## Roadmap: Toward an AI-Driven Repository

This is not just about storage — the plan is to inject AI into every byte of the developer workflow:

- [ ] **AI semantic search**: ask in natural language — "find last week's test report on the payment module" — and AI locates the content
- [ ] **AI online editing**: polish, summarize, or translate Markdown and code directly in the web UI
- [ ] **Code highlighting engine**: native preview support for all mainstream programming languages, not just Markdown

## Your Data Stays in Your Infrastructure

Built on Cloudflare Workers + R2 + D1. Deploy straight to your own CF account and use your own domain. **Zero server ops cost, full control over your data.**

[Get Started](https://hub.x-cmd.com) | [View on GitHub](https://github.com/x-cmd-hub/x-hub)
