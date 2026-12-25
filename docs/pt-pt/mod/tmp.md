---
url: /pt-pt/mod/tmp.md
---
# x tmp

Ferramenta multiplataforma de gestão de ficheiros e diretórios temporários.

Permite obter caminhos temporários, criar ficheiros/diretórios temporários e definir a raiz temporária.

Reconhece automaticamente o diretório temporário do sistema ($TMPDIR), garantindo compatibilidade multiplataforma.


::: tip Usa a variável de ambiente $TMPDIR do sistema como diretório temporário predefinido.
Usa `x tmp root set <path>` para definir uma raiz temporária personalizada.

Usa `x tmp root` ou `x tmp root get` para ver a configuração atual.



**Para programadores**: os subcomandos com o sufixo `_` (path_, mkdir_, mkfile_, root_) são versões internas

de alto desempenho que guardam o resultado na variável `x_` em vez do stdout,

adequadas para reutilização em scripts. Não têm suporte a ajuda nem a conclusão, para reduzir a sobrecarga.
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

Exemplo: ver a raiz temporária atual (get por predefinição)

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

Exemplo: criar um ficheiro vazio no diretório temporário

```sh
x tmp mkfile myfile.txt
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tmp path](/pt-pt/mod/tmp/path.md) | Obter o caminho do diretório temporário, opcionalmente com um subcaminho |
| [x tmp mkfile](/pt-pt/mod/tmp/mkfile.md) | Criar um ficheiro vazio no diretório temporário |
| [x tmp mkdir](/pt-pt/mod/tmp/mkdir.md) | Criar um subdiretório temporário, usa --prefix para sufixo aleatório |
| [x tmp root](/pt-pt/mod/tmp/root.md) | Gestão do diretório raiz temporário (predefinição: get) |
