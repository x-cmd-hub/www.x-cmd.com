---
url: /pt-pt/mod/env/boot.md
---
# x env boot

Injetar as variáveis de ambiente correspondentes na aplicação pkg especificada. Por exemplo, JAVA_HOME do java

## Exemplos

Injetar variáveis de ambiente para java, como JAVA_HOME

```sh
x env boot java
```

## Utilização

```sh
x env boot <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | aplicação pkg e a respetiva versão, formato: &lt;nome do pacote&gt;=&lt;número da versão&gt; |
