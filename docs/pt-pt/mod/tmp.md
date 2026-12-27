---
url: /pt-pt/mod/tmp.md
---
# x tmp

Ferramenta multiplataforma de gerenciamento de arquivos e diretórios temporários.

Suporta obter caminhos temporários, criar arquivos/diretórios temporários e definir a raiz temporária.

Reconhece automaticamente o diretório temporário do sistema ($TMPDIR), garantindo compatibilidade multiplataforma.


::: tip Usa a variável de ambiente $TMPDIR do sistema como diretório temporário padrão.
Use `x tmp root set <path>` para definir uma raiz temporária personalizada.

Use `x tmp root` ou `x tmp root get` para ver a configuração atual.



**Para desenvolvedores**: Os subcomandos com sufixo `_` (path_, mkdir_, mkfile_, root_) são versões internas

de alto desempenho que guardam o resultado na variável `x_` em vez do stdout,

adequados para reutilização em scripts. Não oferecem suporte a ajuda nem conclusão, para reduzir a sobrecarga.
:::


## Exemplos

Exemplo: obter o caminho do diretório temporário do sistema

```sh
x tmp path
```

Exemplo: obter o caminho temporário completo do subcaminho

```sh
x tmp path myapp/logs
```

Exemplo: ver a raiz temporária atual (get por padrão)

```sh
x tmp root
```

Exemplo: obter o diretório raiz temporário atual

```sh
x tmp root get
```

Exemplo: definir um diretório raiz temporário personalizado

```sh
x tmp root set /var/tmp
```

Exemplo: criar um subdiretório no diretório temporário

```sh
x tmp mkdir mydir
```

Exemplo: criar um diretório temporário com sufixo aleatório

```sh
x tmp mkdir --prefix myapp
```

Exemplo: criar um arquivo vazio no diretório temporário

```sh
x tmp mkfile myfile.txt
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tmp path](/pt-pt/mod/tmp/path.md) | Obter o caminho do diretório temporário, opcionalmente com um subcaminho |
| [x tmp mkfile](/pt-pt/mod/tmp/mkfile.md) | Criar um arquivo vazio no diretório temporário |
| [x tmp mkdir](/pt-pt/mod/tmp/mkdir.md) | Criar um subdiretório temporário, use --prefix para sufixo aleatório |
| [x tmp root](/pt-pt/mod/tmp/root.md) | Gerenciamento do diretório raiz temporário (padrão: get) |
