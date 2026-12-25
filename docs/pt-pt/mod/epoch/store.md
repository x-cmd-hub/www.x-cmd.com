---
url: /pt-pt/mod/epoch/store.md
---
# x epoch store

Operações de ficheiros epoch baseadas em repositório (write, read, is, rm); suporta substituições de caminho com --store/--fp


::: info
Resolução de caminho: --fp &lt;path&gt; sobrepõe-se a tudo; caso contrário &lt;--store&gt;/&lt;key&gt; com --store=$___X_CMD_ROOT_DATA/epoch/store por defeito
:::

::: tip
Verificação rápida de frescura de um ficheiro do repositório? Usa `x epoch store --le 5m <key>` — ao omitir o subcomando a predefinição é is
:::

::: tip
Escreveste linhas de metadados (ex. key=v version=2)? `read` obtém apenas a linha 1 (o epoch); usa `cat` / `tail -n +2` / `awk` para o resto
:::

::: tip
Precisas de precisão em milissegundos? Adiciona --real ao write; o ficheiro fica 1710000000.123; is deteta a parte decimal e usa automaticamente precisão em milissegundos
:::


## Exemplos

Exemplo: carimbar os artefactos de build com a época atual

```sh
x epoch store write build-artifacts
```

Exemplo: os artefactos de build estão frescos se tiverem sido carimbados na última hora

```sh
x epoch store is --le 1h build-artifacts
```

Exemplo: ler o timestamp do build (comparável em scripts)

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

Cenário: inspecionar o ficheiro completo (incluindo linhas de metadados) após a gravação

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

Cenário: timestamp na cache do utilizador + verificação de TTL de 1 dia

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | Gravar a época atual em &lt;store&gt;/&lt;key&gt; (linha 1 = epoch, linhas seguintes = metadados) |
| [x epoch store read](#x-epoch-store-read) | Ler e imprimir &lt;store&gt;/&lt;key&gt; (apenas a linha 1, o epoch) |
| [x epoch store is](#x-epoch-store-is) | Verificar se &lt;store&gt;/&lt;key&gt; está dentro de uma duração em relação a agora (requer --le e/ou --ge) |
| [x epoch store exist](#x-epoch-store-exist) | Verificar se &lt;store&gt;/&lt;key&gt; existe (via resolução do repositório; sai com 0/1, sem saída) |
| [x epoch store rm](#x-epoch-store-rm) | Remover &lt;store&gt;/&lt;key&gt; (sem erro se o ficheiro estiver ausente) |
| [x epoch store which](#x-epoch-store-which) | Imprimir o caminho resolvido de &lt;store&gt;/&lt;key&gt; (sem E/S de ficheiros, apenas resolução de caminho) |


### x epoch store write

Gravar a época atual em &lt;store&gt;/&lt;key&gt; (linha 1 = epoch, linhas seguintes = metadados)


- **Exemplos**:

Exemplo: carimbar os artefactos de build com a época atual

```sh
x epoch store write build-artifacts
```

Exemplo: gravar no formato real (is deteta automaticamente a precisão em milissegundos)

```sh
x epoch store write --real build-artifacts
```

Exemplo: gravar o epoch e depois anexar linhas de metadados; usa --fp para a cache do utilizador

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **Utilização**:

```sh
x epoch store write [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--real` | Gravar segundos fracionários (ex. 1710000000.123); is usa automaticamente precisão em milissegundos |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório (predefinição $___X_CMD_ROOT_DATA/epoch/store) |
| `--fp` &lt;path&gt; | Usar um caminho de ficheiro completo explícito (substitui --store + &lt;key&gt;) |


### x epoch store read

Ler e imprimir &lt;store&gt;/&lt;key&gt; (apenas a linha 1, o epoch)


- **Exemplos**:

Exemplo: ler o timestamp dos artefactos de build

```sh
x epoch store read build-artifacts
```

Exemplo: usa --fp para um caminho explícito na cache do utilizador

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Utilização**:

```sh
x epoch store read [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de ficheiro completo explícito |


### x epoch store is

Verificar se &lt;store&gt;/&lt;key&gt; está dentro de uma duração em relação a agora (requer --le e/ou --ge)


- **Exemplos**:

Exemplo: os artefactos de build estão frescos se tiverem sido carimbados na última hora

```sh
x epoch store is --le 1h build-artifacts
```

Exemplo: os metadados do pacote têm entre 1 e 5 minutos

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

Exemplo: usa --fp para verificar o TTL de 1 dia na cache do utilizador

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

Exemplo: a cache existe mas tem mais de 1 hora — precisa de ser regenerada

```sh
x epoch store is --ge 1h build-artifacts
```

- **Utilização**:

```sh
x epoch store is [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | Limite superior: deve estar dentro desta duração em relação a agora (obrigatório a menos que --ge seja indicado); --in é um sinónimo |
| `--ge` &lt;duration&gt; | Limite inferior: deve ter no mínimo esta idade (ex. 1h = há pelo menos 1 hora) |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de ficheiro completo explícito (substitui --store + &lt;key&gt;) |


### x epoch store exist

Verificar se &lt;store&gt;/&lt;key&gt; existe (via resolução do repositório; sai com 0/1, sem saída)


- **Exemplos**:

Exemplo: continuar apenas se o ficheiro de cache existir

```sh
x epoch store exist build-artifacts
```

Exemplo: a cache existe e tem mais de 1 hora — precisa de ser regenerada

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **Utilização**:

```sh
x epoch store exist [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de ficheiro completo explícito |


### x epoch store rm

Remover &lt;store&gt;/&lt;key&gt; (sem erro se o ficheiro estiver ausente)


- **Exemplos**:

Exemplo: limpar o carimbo do build (sem erro se ausente)

```sh
x epoch store rm build-artifacts
```

Exemplo: usa --fp para remover um caminho explícito na cache do utilizador

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Utilização**:

```sh
x epoch store rm [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de ficheiro completo explícito |


### x epoch store which

Imprimir o caminho resolvido de &lt;store&gt;/&lt;key&gt; (sem E/S de ficheiros, apenas resolução de caminho)


- **Exemplos**:

Exemplo: imprimir o caminho completo de &lt;store&gt;/build-artifacts

```sh
x epoch store which build-artifacts
```

Exemplo: usa --store para ver o caminho resolvido num diretório personalizado

```sh
x epoch store which --store /tmp/alt build-artifacts
```

Exemplo: --fp apenas imprime o caminho explícito na cache do utilizador

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Utilização**:

```sh
x epoch store which [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--store` &lt;dir&gt; | Substituir o diretório do repositório |
| `--fp` &lt;path&gt; | Usar um caminho de ficheiro completo explícito |
