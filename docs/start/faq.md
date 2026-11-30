---
url: /start/faq.md
---

# X-CMD Frequently Asked Questions

## Q0: Why [1min](/1min/.md) Uses Shell Instead of Higher-Level Languages

I've implemented similar solutions in TypeScript, Go, Rust, and C before choosing to explore Shell and AWK. The main considerations were:

::::ul
:::li Universal Availability
Shell and AWK exist on most server systems, requiring no additional runtime during download
:::

:::li Strong Glue Capability
Shell has excellent system interaction capabilities, suitable for wrapping and extending
:::

:::li Fast Startup
Shell startup time is extremely fast, minimizing the overhead introduced by wrapping
:::
::::

There have been many detailed considerations over the past three years. For example, POSIX Shell and AWK have many limitations and execution efficiency issues; some trade-offs and detours were made along the way. I'll write about the technical evolution details in a separate article later.

## Q1: Conflicts and Overrides with Similar Software

> **Original Question**: I use .zshrc to configure ohmyzsh + starship theme along with some plugins and many settings. Will x-cmd take priority over mine?

x-cmd is designed to avoid common variable and function conflicts as much as possible.

Taking nvm as an example:
- After installing nvm and then x-cmd, nvm still works
- If you also use x-cmd env to install node, which one gets used depends on the loading order in bashrc/zshrc — **the later one overrides the earlier one**

Similarly, if you use both ohmyzsh themes and x-cmd themes, the later one will override the earlier. Disabling x-cmd themes generally won't affect ohmyzsh themes. If you find any bugs, please report them on [GitHub Issues](https://github.com/x-cmd/x-cmd/issues).

## Q2: x-cmd's Impact on the Environment

::::ul
:::li Design Philosophy
Light, fast, transparent, and low-invasive
:::

:::li Loading Method
Only adds one line of loading code to bashrc/zshrc with x-cmd special comments, which can be manually commented out at any time if you don't want to load it
:::

:::li Storage Location
All caches, packages, and installation directories are under `$HOME/.x-cmd.root`
:::
::::

I imagine x-cmd as an AK47: simple design, high reliability, powerful firepower, **capable of operating in harsh environments** (works on alpine's ash, debian's dash, with consistent user experience).

**The difference is that x-cmd also has summoning capabilities**: pkg introduces binary software and other scripting language ecosystems, and the curl-based webclient can easily call cloud/AI services.

## Q3: x-cmd's Impact on Shell Startup Speed

**x-cmd has made considerable optimizations at startup**:

::::ul
:::li Loading Time
Taking MacBook M1 as an example:
- bash loading takes about 50ms
- zsh loading takes about 120ms (half of which is spent on bash-completion/zsh-completion loading)
:::

:::li Future Optimization
These two frameworks will be completely replaced by x-cmd's advise framework, with a design goal of under 50ms
:::

:::li Extreme Performance
When x-cmd is introduced as a shell library, loading takes about 13ms on MacBook M1. Planning to spend another 10ms loading advise, completing the load within 25ms
:::
::::

Already does more than many frameworks (asdf/nvm/pyenv + oh-my-zsh), but with less loading time.

## Q4: Can x-cmd Be Customized and Extended

Yes, and this is the most important goal.

### For Shell Users

1. Simply define a `___x_cmd_<name>` function, and you can use it via `x <name>`
2. There are many areas to explore further: quick custom completions (involves advise module refinement), AI prompts (interface standardization), help generation
3. Better specifications will be provided later

### For Python/Node/Perl/Ruby Users

1. As a POSIX Shell professional development team, we don't recommend using POSIX Shell for development — there are too many compatibility issues to consider
2. Most of the time, use python/node/perl/ruby for development; these languages are standardized with universal package management tools. Deployment issues are solved by x-cmd pkg and mod
3. After writing the script, in any environment with x-cmd installed, just run `x <script path>`, and x-cmd will automatically resolve dependencies and execute

## Q5: Configuration Sync and Export

> **Original Question**: For theme and env modules, is there a configuration sync/migration/export feature? Multi-platform configuration

The hub module and hub service will be released soon to solve this problem, managing the upload and download of configuration files. The cautious approach isn't due to feature implementation issues, but rather careful consideration needed for privacy and encryption/security protection of important data.

Feeling the weight of expectations, but need time to proceed carefully, not wanting to introduce compatibility issues by adding features.

## Q6: [pkg](/pkg/.md), [mod](/mod/.md), and Feature Enhancement

> **Original Question**: Tool apps have been enhanced, but do users who want out-of-the-box/less configuration tend to prefer devutils or more visual apps?

::::ul
:::li Coexistence
x-cmd doesn't exclude any existing tools, striving for harmonious coexistence with existing tools even when functionality overlaps
:::

:::li General Scenarios
Design goals target general scenarios, usable in both local development environments and by ops engineers on unfamiliar servers — extremely low invasiveness
:::

:::li UI Design
Pursuing simple but efficient components, providing solutions in different domains with the same interaction patterns. gh, gt, and gl operations, naming, and interactions are kept as consistent as possible
:::

:::li Targeting Professional Users
The design ultimately targets professional users. Entry-level users are a temporary state; frequent users will inevitably become professional users. Many considerations were made to increase entry-level user friendliness, with many commands working out of the box
:::

:::li Occam's Razor
Don't multiply entities beyond necessity. Won't introduce transitional concepts just to lower the learning curve; these redundant concepts increase complexity when users reach professional levels. Let users get started faster through demonstrations, tldr, specific examples, and scenarios
:::
::::

The emergence of AI convinces me that maintaining professional precision and simplicity is right — AI itself can provide users with sufficient guidance.

## Q7: [Shortcut Configuration Requirements](/mod/.md)

1. Users can choose to trigger x-cmd's fzf installation with `x fzf`, or install fzf using their own methods and use it as recommended on the official website
2. x-cmd's goal is to provide users with more convenient possibilities while minimizing other costs of these possibilities
