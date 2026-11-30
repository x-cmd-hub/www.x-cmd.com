---
url: /mod/se.md
---
# x se

Search and browse Stack Exchange

## Examples

Example: Search for 'how to use jq' questions

```sh
x se search "how to use jq"
```

Example: Search bash questions on Ask Ubuntu

```sh
x se :au "bash loop"
```

Example: Search python json on Stack Overflow

```sh
x se :so "python json"
```

Example: Get answer for question ID 75261408

```sh
x se question 75261408
```

Example: Interactively view question answers

```sh
x se question --app 75261408
```

Example: Get all answers for the question

```sh
x se question --showall 75261408
```

Example: Get answer by ID

```sh
x se answer 75261409
```

Example: List all supported sites

```sh
x se site ls
```

Example: View domain for stackoverflow site

```sh
x se site domain stackoverflow
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x se search](/mod/se/search.md) | Search the questions meeting certain criteria |
| [x se question](/mod/se/question.md) | Get the question answer |
| [x se answer](/mod/se/answer.md) | Get the given answer |
| [x se site](/mod/se/site.md) | See the list of site |
| [x se ddgo](/mod/se/ddgo.md) | Search for relevant information on the Stack Exchange website using DuckDuckGo |
