---
url: /mod/xq/cookbook-1.md
---

# xq - Your XML and HTML Swiss Army Knife

When working with XML and HTML data, you often encounter messy formatting and difficulty extracting specific information. xq, this powerful command-line tool, is like a Swiss Army knife that helps you easily handle various challenges! It can format messy code, precisely extract needed data, and even convert data into easy-to-use JSON format.

The `x xq` module automatically prepares the xq tool for you and provides convenient features like interactive repl.

## Formatting XML and HTML: Making Code Readable

One of xq's most praised features is its powerful formatting capability. It can transform messy XML and HTML code into well-organized structures, improving readability and maintainability.

**Formatting XML files:**

Just one simple command:

```bash
x xq <your-xml-file-path>
```

Replace `<your-xml-file-path>` with your actual XML file path. xq will automatically beautify your XML code and display it in a clear format.

**Formatting HTML files:**

For HTML files, just add the `-m` parameter:

```bash
x xq -m <your-html-file-path>
```

Similarly, replace `<your-html-file-path>` with your actual HTML file path.

**Processing XML data from pipes:**

If your XML data comes from a pipe, for example:

```bash
x html testdata 301 | x xq
```

xq can handle it perfectly, directly formatting the XML data output from the pipe.

## XPath and CSS Selectors: Precise Data Extraction

xq's real power lies in its strong data extraction capabilities. You can use XPath and CSS selectors to extract target data with surgical precision.

**XPath Selectors:**

- Extract text content of all nodes named "body":

```bash
x html testdata 301 | x xq -x "//body"
```

- Extract the value of the "code" attribute for all "h1" nodes:

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**CSS Selectors:**

- Extract content using CSS selector "body > center":

```bash
x html testdata 301 | x xq -q "body > center"
```

- Extract the value of the "attr" attribute for nodes matching CSS selector "head > center":

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- Extract "head" node content including tags:

```bash
x html testdata 301 | x xq -n -q "head"
```

## JSON Output: Seamless Integration with Other Tools

xq can not only extract data but also convert extracted data into JSON format, enabling seamless integration with other tools and workflows.

```bash
x html testdata 301 | x xq -j
```

This command converts the processed XML/HTML data into JSON structure. You can use options like `--compact` and `-d` (set maximum depth) to adjust the JSON output format.

## Advanced Options: Fine-Grained Control

xq also provides some advanced options for more precise control over its behavior:

- `-c|--color`: Enable colored output for more prominent results.
- `--no-color`: Disable colored output.
- `--indent <number>`: Set the number of indentation spaces to control code layout.
- `--tab`: Use tabs for indentation.
- `-e|--extract <selector>`: Extract a single node for more precise data targeting.

::: tip
xq supports XPath and CSS selectors for precise data extraction from XML/HTML
:::

## Summary: Say Goodbye to XML/HTML Processing Challenges

xq is a powerful, flexible, and easy-to-use XML and HTML processing tool. It combines formatting, data extraction, and JSON conversion in one, making it an indispensable assistant for every developer and data scientist. Try these examples now, explore more features of xq, and say goodbye to XML/HTML processing headaches!
