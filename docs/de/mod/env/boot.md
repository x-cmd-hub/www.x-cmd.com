---
url: /de/mod/env/boot.md
---
# x env boot

Entsprechende Umgebungsvariablen in die angegebene pkg-Anwendung einfügen. Beispielsweise JAVA_HOME von java

## Beispiele

Umgebungsvariablen für Java injizieren, z. B. JAVA_HOME

```sh
x env boot java
```

## Verwendung

```sh
x env boot <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | pkg-Anwendung und ihre Version, Format: &lt;Paketname&gt;=&lt;Versionsnummer&gt; |
