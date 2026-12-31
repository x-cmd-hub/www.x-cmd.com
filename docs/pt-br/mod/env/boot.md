---
url: /pt-br/mod/env/boot.md
---
# x env boot

Injetar as variáveis de ambiente correspondentes no aplicativo pkg especificado. Por exemplo, JAVA_HOME do java

## Exemplo

Injetar variáveis de ambiente para java, como JAVA_HOME

```sh
x env boot java
```

## Uso

```sh
x env boot <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | aplicativo pkg e sua versão, formato: &lt;nome do pacote&gt;=&lt;número da versão&gt; |
