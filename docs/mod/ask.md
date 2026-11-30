---
url: /mod/ask.md
---
# x ask

Send a request to AI and get a response.



Features:
- Filters out extra explanations and thinking, outputs only the clean result
- Supports code generation, text processing, Q&A and more


::: tip Best practices:
1. Be specific in your request for direct results
2. Specify programming language when requesting code
3. Returns non-zero exit code on failure, script-friendly
:::


## Examples

Example: ask AI for an explanation

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

Example: generate Python code

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

Example: generate Conventional Commits message

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

Example: translate text, output only translation

```sh
x ask "Translate 'hello world' into French, output translation only"
```

Example: summarize long text into bullet points

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## Usage

```sh
x ask
```