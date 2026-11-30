---
url: /mod/scorecard/cookbook-1.md
---

# x scorecard - OpenSSF Scorecard Security Assessment

OpenSSF Scorecard is a project developed by the Open Source Security Foundation (OpenSSF) that automates the assessment of open-source project security and best practice compliance. The `x scorecard` module wraps the scorecard.dev API service into simpler commands, making it easier for developers and users to use Scorecard to identify potential security risks.

## Get Help

Run the `x scorecard help` command to get help information for all available subcommands and options.

## View Project Security Score (info/i)

Use the `info` or `i` subcommand to view the OpenSSF Scorecard score for a specified open-source project. You can specify the project address, such as a GitHub repository address.

```bash
x scorecard info github.com/ossf/scorecard
```

This command displays the project's scoring results. You can also use `--json`, `--yaml`, `--csv` parameters to specify output format:

```bash
x scorecard info --json github.com/ossf/scorecard  # JSON format output
x scorecard info --yaml github.com/ossf/scorecard  # YAML format output
x scorecard info --csv github.com/ossf/scorecard   # CSV format output
```

## Search Supported Projects (search/s)

Use the `search` or `s` subcommand to search for open-source projects supported by OpenSSF Scorecard. You can provide keywords for searching:

```bash
x scorecard search kubernetes
```

## Open Project Report (open)

Use the `open` subcommand to open the OpenSSF Scorecard report for a specified project:

```bash
x scorecard open github.com/ossf/scorecard
```

This will open the project's Scorecard report page (if your system has a default browser configured).

## Update Local Index (update)

The `update` subcommand is used to update local Scorecard index data, ensuring you have the latest project information:

```bash
x scorecard update
```

## Examples

::::ul
:::li Display Project's OpenSSF Scorecard
`x scorecard info github.com/ossf/scorecard`
:::

:::li Search for projects containing "kubernetes" keyword
`x scorecard search kubernetes`
:::

:::li Open Project's OpenSSF Scorecard Report
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard can help you assess the security of open-source projects
:::

## More Information

Please visit [https://x-cmd.com](https://x-cmd.com) for more information.
