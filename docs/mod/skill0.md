---
url: /mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0 is a special class of skill, designed as the zero-skill. It aggregates meta-knowledge across domains, including best practices + data/behavioral conventions (e.g., rule, score). We reduce information density and urge the LLM to use tools to fetch in real time from first-party docs, the network, and the skill community based on the current environment (e.g., x rfc, x cve, x wkp, agent-browser), execute based on understanding, and form the most suitable personalized skill set + memory.


::: tip
General skills provide latest operational guides, data, knowledge, and methodology (rich content, but may not be continuously updated). Skill0 aggregates meta-knowledge across domains (best practices + data/behavioral conventions, e.g., rule, score), carries less (by design), and urges the LLM to use the right tools (x wkp / x rfc / x cve, browsers, search engines, etc.) to fetch the latest knowledge and the practices most suited to the current environment.
:::

::: tip The LLM continuously updates its training data, methodology, and chain-of-thought, but data hallucinations have no solution — you can't expect it to be lossless compression. Community and personal skills may be outdated or have security issues.
The idea: leverage the LLM's continuously-updating ability to read external skills; once understood, verify via first-party data + formal logic given the current environment, and form a personalized skill set + memory.
:::


## Examples

List all sub-skills.

```sh
x skill0 ls
```

TSV output for downstream processing.

```sh
x skill0 ls --tsv
```

Resolve ccal to its SKILL.md path.

```sh
x skill0 which ccal
```

By bucket/slug form.

```sh
x skill0 which data/ccal
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x skill0 ls](/mod/skill0/ls.md) | List skill0 catalog. Table on TTY, TSV on pipe. |
| [x skill0 which](/mod/skill0/which.md) | Resolve a sub-skill name to its absolute path. |
