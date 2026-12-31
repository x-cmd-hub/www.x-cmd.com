---
url: /pt-br/mod/epoch/store.md
---
# x epoch store

Operações de arquivos epoch baseadas em repositório (write, read, is, rm); suporta substituições de caminho com --store/--fp


::: info
Resolução de caminho: --fp &lt;path&gt; sobrescreve tudo; caso contrário &lt;--store&gt;/&lt;key&gt; com --store=$___X_CMD_ROOT_DATA/epoch/store por padrão
:::

::: tip
Verificação rápida de frescor de um arquivo do repositório? Use `x epoch store --le 5m <key>` — omitindo o subcomando o padrão é is
:::

::: tip
Escreveu linhas de metadados (ex. key=v version=2)? `read` pega apenas a linha 1 (o epoch); use `cat` / `tail -n +2` / `awk` para o resto
:::

::: tip
Precisa de precisão em milissegundos? Adicione --real ao write; o arquivo fica 1710000000.123; is detecta a parte decimal e usa automaticamente precisão em milissegundos
:::


## Exemplo

Exemplo: carimbar os artefatos de build com a época atual

```sh
x epoch store write build-artifacts
```

Exemplo: os artefatos de build estão frescos se foram carimbados na última hora

```sh
x epoch store is --le 1h build-artifacts
```

Exemplo: ler o carimbo de data/hora do build (comparável em scripts)

```sh
x epoch store read build-artifacts
```

Exemplo: limpar o carimbo do build (sem erro se ausente)

```sh
x epoch store rm build-artifacts
```

Cenário: carimbar metadados do pacote + verificação de TTL de 7 dias (fluxo completo)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Cenário: inspecionar o arquivo completo (incluindo linhas de metadados) após a gravação

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

Cenário: carimbo de data/hora no cache do usuário + verificação de TTL de 1 dia

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | Gravar a época atual em &lt;store&gt;/&lt;key&gt; (linha 1 = epoch, linhas seguintes = metadados) |
| [x epoch store read](#x-epoch-store-read) | Ler e imprimir &lt;store&gt;/&lt;key&gt; (apenas a linha 1, o epoch) |
| [x epoch store is](#x-epoch-store-is) | Verificar se &lt;store&gt;/&lt;key&gt; está dentro de uma duração em relação a agora (requer --le e/ou --ge) |
| [x epoch store exist](#x-epoch-store-exist) | Verificar se &lt;store&gt;/&lt;key&gt; existe (via resolução do repositório; sai com 0/1, sem saída) |
| [x epoch store rm](#x-epoch-store-rm) | Remover &lt;store&gt;/&lt;key&gt; (sem erro se o arquivo estiver ausente) |
| [x epoch store which](#x-epoch-store-which) | Imprimir o caminho resolvido de &lt;store&gt;/&lt;key&gt; (sem E/S de arquivos, apenas resolução de caminho) |


### x epoch store write

Gravar a época atual em &lt;store&gt;/&lt;key&gt; (linha 1 = epoch, linhas seguintes = metadados)


- **Exemplo**:

Exemplo: carimbar os artefatos de build com a época atual

```sh
x epoch store write build-artifacts
```

Exemplo: gravar no formato real (is detecta automaticamente a precisão em milissegundos)

```sh
x epoch store write --real build-artifacts
```

Exemplo: gravar o epoch e depois anexar linhas de metadados; use --fp para o cache do usuário

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **Uso**:

```sh
x epoch store write [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--real` | Gravar segundos fracionários (ex. 1710000000.123); is usa automaticamente precisão em milissegundos |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório (padrão $___X_CMD_ROOT_DATA/epoch/store) |
| `--fp` &lt;path&gt; | Usar um caminho de arquivo completo explícito (substitui --store + &lt;key&gt;) |


### x epoch store read

Ler e imprimir &lt;store&gt;/&lt;key&gt; (apenas a linha 1, o epoch)


- **Exemplo**:

Exemplo: ler o carimbo de data/hora dos artefatos de build

```sh
x epoch store read build-artifacts
```

Exemplo: use --fp para um caminho explícito no cache do usuário

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Uso**:

```sh
x epoch store read [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de arquivo completo explícito |


### x epoch store is

Verificar se &lt;store&gt;/&lt;key&gt; está dentro de uma duração em relação a agora (requer --le e/ou --ge)


- **Exemplo**:

Exemplo: os artefatos de build estão frescos se foram carimbados na última hora

```sh
x epoch store is --le 1h build-artifacts
```

Exemplo: os metadados do pacote têm entre 1 e 5 minutos

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

Exemplo: use --fp para verificar o TTL de 1 dia no cache do usuário

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

Exemplo: o cache existe mas tem mais de 1 hora — precisa ser regenerado

```sh
x epoch store is --ge 1h build-artifacts
```

- **Uso**:

```sh
x epoch store is [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | Limite superior: deve estar dentro desta duração em relação a agora (obrigatório a menos que --ge seja informado); --in é um sinônimo |
| `--ge` &lt;duration&gt; | Limite inferior: deve ter no mínimo esta idade (ex. 1h = pelo menos 1 hora atrás) |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de arquivo completo explícito (substitui --store + &lt;key&gt;) |


### x epoch store exist

Verificar se &lt;store&gt;/&lt;key&gt; existe (via resolução do repositório; sai com 0/1, sem saída)


- **Exemplo**:

Exemplo: continuar somente se o arquivo de cache existir

```sh
x epoch store exist build-artifacts
```

Exemplo: o cache existe e tem mais de 1 hora — precisa ser regenerado

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **Uso**:

```sh
x epoch store exist [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de arquivo completo explícito |


### x epoch store rm

Remover &lt;store&gt;/&lt;key&gt; (sem erro se o arquivo estiver ausente)


- **Exemplo**:

Exemplo: limpar o carimbo do build (sem erro se ausente)

```sh
x epoch store rm build-artifacts
```

Exemplo: use --fp para remover um caminho explícito no cache do usuário

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Uso**:

```sh
x epoch store rm [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de arquivo completo explícito |


### x epoch store which

Imprimir o caminho resolvido de &lt;store&gt;/&lt;key&gt; (sem E/S de arquivos, apenas resolução de caminho)


- **Exemplo**:

Exemplo: imprimir o caminho completo de &lt;store&gt;/build-artifacts

```sh
x epoch store which build-artifacts
```

Exemplo: use --store para ver o caminho resolvido em um diretório personalizado

```sh
x epoch store which --store /tmp/alt build-artifacts
```

Exemplo: --fp apenas imprime o caminho explícito no cache do usuário

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Uso**:

```sh
x epoch store which [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de arquivo completo explícito |
