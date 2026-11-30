---
url: /mod/clawhub.md
---
# x clawhub

ClawHub is the skill marketplace provided by the OpenClaw team, offering a curated collection of quality skill packages.

The clawhub module is x-cmd's lightweight CLI wrapper for the ClawHub platform API, enabling you to search, view, download, publish and manage skill packages.


::: tip Users in China are accelerated by default via a mirror site (cn.clawhub-mirror.com) powered by Huoshang Engine.
The mirror may experience synchronization delays — newly published skills might be temporarily unavailable.

To switch back to the main site, run `x clawhub --cfg endpoint="https://clawhub.ai"`.
:::

::: tip
Run `x clawhub login` first to use auth-required features like publishing
:::

::: tip
ClawHub API - https://clawhub.ai/api/v1/openapi.json
:::


## Examples

Browse newest skills

```sh
x clawhub explore
```

View top 10 trending skills

```sh
x clawhub explore --sort trending --limit 10
```

Search for skills containing http

```sh
x clawhub search "http"
```

View skill details

```sh
x clawhub skill get ontology
```

Download skill package to file

```sh
x clawhub download ontology -o ./ontology.zip
```

Login with token

```sh
x clawhub login clh_xxxx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub --cfg](/mod/clawhub/--cfg.md) | Manage config items (view/set/delete) |
| [x clawhub --cur](/mod/clawhub/--cur.md) | View current effective config values |
| [x clawhub login](/mod/clawhub/login.md) | Login ClawHub account |
| [x clawhub logout](/mod/clawhub/logout.md) | Logout ClawHub account |
| [x clawhub whoami](/mod/clawhub/whoami.md) | View current logged-in account information |
| [x clawhub account](/mod/clawhub/account.md) | Account management (whoami/login/logout) |
| [x clawhub explore](/mod/clawhub/explore.md) | Browse newest skills |
| [x clawhub search](/mod/clawhub/search.md) | Search ClawHub skill marketplace |
| [x clawhub skill](/mod/clawhub/skill.md) | Skill management (search/get/publish/delete/transfer) |
| [x clawhub download](/mod/clawhub/download.md) | Download a skill package |
| [x clawhub check](/mod/clawhub/check.md) | Check local skill directory for pre-publish issues |
| [x clawhub preview](/mod/clawhub/preview.md) | Create skill publish preview in /tmp |
| [x clawhub publish](/mod/clawhub/publish.md) | Full publish workflow (check -&gt; preview -&gt; upload) |
