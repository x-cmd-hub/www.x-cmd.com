---
url: /mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

Classify content into predefined categories with LLM (--category defines candidates, positional `-` reads stdin)


::: info classify uses an LLM to classify content into predefined categories.
Define candidate categories with --category &lt;name&gt; &lt;description&gt; (repeatable).

Content to classify is passed as arguments; a leading `-` (or `--pipe`, before content args) reads from stdin/pipe,

and if arguments are also given, stdin is appended as a &lt;STDIN&gt; block.

Without content (and no `-`), it exits with an error.

Output has two sections: the category name on the first line, followed by a multiline markdown reason.

If nothing fits, the category is UNKNOWN and the reason lists candidates in likelihood order.
:::


## Examples

Example: Classify user feedback

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

Example: Use `-` to classify piped content

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## Usage

```sh
x agent classify [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-`, `--pipe` | Read content from stdin/pipe, appended as a &lt;STDIN&gt; block after argument content (must precede content args) |
| `--category` | Define a candidate category: --category &lt;name&gt; &lt;description&gt; (repeatable) |
