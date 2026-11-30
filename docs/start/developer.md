---
url: /start/developer.md
---

# Introduction for Developers

As a scripting enthusiast, x-cmd's goal can be summarized in one sentence:

> How to make the scripts we write deploy and run quickly in different environments.

## Problems to Solve

::::ol
:::li Download script
:::

:::li Install runtime dependencies
Download script language environment on demand, trigger dependency library installation, trigger execution
:::
::::

If continuing with TypeScript/Node.js or Golang, it would be quite easy. In fact, the early first version was written in TypeScript, implementing functionality similar to npx. Later, due to startup efficiency issues, it was rewritten in Go. Until three years ago, began exploring possible solutions in bash and posix-shell. After three years of exploration, x-cmd finally took shape.

## Today's x-cmd Can Basically Do What asdf Does

::::ul
:::li Feature Coverage
asdf functionality (asdf = nvm + pyenv + sdkman + various language environment managers)
:::

:::li Technical Differences
asdf is written in bash, x-cmd uses more compatible posix-shell and awk. As a latercomer, x-cmd has much smaller loading and startup time overhead
:::

:::li Package Count
asdf installable tools (800+) are relatively more than x-cmd (500+). To ensure download source stability and security, x-cmd directly repackages and releases most tools, which is a lot of work
:::

:::li Ecosystem Complementarity
x-cmd provides an asdf module; asdf users can use the asdf module to directly access asdf's vast ecosystem. asdf depends on git; x-cmd can automatically download and install git in the local user environment when global git installation isn't convenient, using the lowest invasive principle
:::
::::

## Git Enhancement

::::ul
:::li git Module
Provides enhancements for common git domain commands — for example, permanently deleting a file from a repository
:::

:::li gitconfig Module
Provides declarative configuration functionality for projects
:::

:::li githook
Provides functionality similar to husky
:::

:::li CLI Tools
Lightweight but highly interactive [gh](/mod/gh.md), [gt](/mod/gt.md) and other common git service CLIs implemented in sh/awk
:::
::::

## AI/LLM

(To be added)

## Enhancements for Different Development Environment Systems

(To be added)

## Quick Access to Cloud Service CLI Tools

(To be added)
