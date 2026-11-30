---
url: /mod/gemini.md
---
# x gemini

Use Gemini AI models


::: tip
- Get Gemini API key: https://aistudio.google.com/app/api-keys
- Interactive env use `x gemini init` to initialize configuration. The configure will be saved locally.
- Run command `x gemini --cfg apikey=<apikey>` to add access apikey.
- It can be quickly used via the @gemini command
- Note: x-cmd gemini module (including @gemini) is based on Gemini API, not the official Google gemini-cli. To use the official CLI, run `x env use gemini-cli`, then use the `gemini` command
:::


## Examples

Generate Git commit messages

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

Translate the file content into Chinese (using alias)

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Upload an image to the AI and generate content.(using alias)

```sh
@gemini --file pic.jpg  what is it
```

Translate the content of the file into Chinese

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Calculate the number of tokens consumed

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

List all models

```sh
x gemini model ls
```

Chatting based on Wikipedia content on CentOS

```sh
x wkp extract CentOS | @gemini
```
## Introduction

The Gemini module is the command-line tool for Google's large model Gemini, driven by x-cmd, primarily utilizing posix shell, awk, and curl to function.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini init](/mod/gemini/init.md) | Initialize the configuration using interactive mode |
| [x gemini --cfg](/mod/gemini/--cfg.md) | Manage config item like apikey, etc |
| [x gemini --cur](/mod/gemini/--cur.md) | current session default value management |
| [x gemini model](/mod/gemini/model.md) | Get model information |
| [x gemini chat](/mod/gemini/chat.md) | chat with gemini |
| [x gemini gg](/mod/gemini/gg.md) | Call Google Search tool in Gemini AI, do not output the URL of the search result source by default |
| [x gemini cli](/mod/gemini/cli.md) | Utilizing Google's officially released Gemini CLI |
