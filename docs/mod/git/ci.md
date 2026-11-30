---
url: /mod/git/ci.md
---
# x git ci

Record changes to the repository with optional AI-generated commit message


::: tip Without `-m`, automatically calls AI to generate a Conventional Commits compliant message based on `git diff`.
With `-m`, uses the specified message. Other arguments are passed through to native `git commit`.
:::


## Examples

Example: Auto-generate commit message with AI (based on git diff)

```sh
x git ci
```

Example: Commit with specified message

```sh
x git ci -m 'feat: add user login'
```

Example: Combine -m with --author

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## Usage

```sh
x git ci|commit <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `git commit` options (--amend, --author, -S, etc.) |
