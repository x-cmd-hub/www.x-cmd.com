---
url: /mod/rfc/cookbook-1.md
---

# Command Line RFC Query with Interactive Preview

## Interactive RFC Document Preview

**RFC (Request for Comments) documents** are the authoritative collection of Internet standards and practices, covering various network protocols, system architectures, best practices, and more. With `x rfc`, you can quickly browse and consult these documents without manually downloading or searching.

Simply execute the following command to open the interactive APP and quickly preview basic RFC document information:

```sh
x rfc
```

![x rfc](/image/mod/rfc.1_1.webp)

In the interactive APP:

::::ul
:::li Left Table
Browse RFC document IDs and titles to quickly locate target documents
:::

:::li Right Preview Window
Displays key information about the document, such as author, publication date, related RFC references, etc.
:::

:::li Next Steps
After selecting a document and pressing Enter, you can view the full document content in split-screen mode
:::
::::

## View Specific RFC Documents

If you already know the RFC document number, you can directly view its full content. For example, to view `RFC 1003`:

```sh
x rfc 1003
```

![x rfc 1003](/image/mod/rfc.1_2.webp)

This will directly open the RFC 1003 document, allowing you to quickly obtain relevant technical specifications or standard descriptions.

## Online RFC Document Search

If you're unsure of the specific RFC document number and want to find content related to a certain topic, you can use `x rfc :` for online search.

This command is equivalent to `x rfc ddgo` (shortcut for DuckDuckGo search), which can find documents matching the topic on the RFC website and present search results in an interactive APP. For example, to find RFC documents related to CSV:

```sh
x rfc : csv
```

![x rfc : 1](/image/mod/rfc.1_3.webp)
![x rfc : 2](/image/mod/rfc.1_4.webp)

In the interactive APP:

::::ul
:::li Left Table
Lists search result titles for quick understanding of related documents
:::

:::li Right Preview Window
Displays detailed information about search results, such as introduction, URL, etc.
:::

:::li Next Steps
After selecting a search result and pressing Enter, a shortcut menu for next steps will be provided, such as exporting search results, opening the corresponding URL in browser, etc.
:::
::::

::: tip
Use `x rfc :` to quickly search RFC documents, very convenient
:::

---
[More] For more information about the rfc module, please visit x-cmd official website - x-cmd.com/mod/rfc
