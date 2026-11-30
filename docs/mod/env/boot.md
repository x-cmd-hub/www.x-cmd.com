---
url: /mod/env/boot.md
---
# x env boot

Inject corresponding environment variables into the specified pkg application. For example, JAVA_HOME of java

## Examples

Inject environment variables for java, such as JAVA_HOME

```sh
x env boot java
```

## Usage

```sh
x env boot <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | pkg application and its version, format: &lt;package name&gt;=&lt;version number&gt; |
