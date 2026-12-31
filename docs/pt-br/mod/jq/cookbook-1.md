---
url: /pt-br/mod/jq/cookbook-1.md
---

# x jq (1): ferramenta interativa de exploração de dados JSON

## 1. Introdução: desafios e soluções para o processamento de dados JSON

No desenvolvimento de software moderno, o JSON (JavaScript Object Notation) virou o padrão de fato para troca de dados. No entanto, processar diretamente grandes volumes de dados JSON pode ser muito trabalhoso, especialmente em ambientes de linha de comando. O `jq` é uma poderosa ferramenta de linha de comando para processamento de JSON que permite consultar, transformar e filtrar dados JSON usando uma DSL (Domain-Specific Language) no estilo de programação funcional.

Embora o `jq` seja poderoso, a sua sintaxe imperativa e as expressões complexas podem ter uma curva de aprendizado para quem está começando. Para resolver isso, o site [jqplay.org](https://jqplay.org) e a solução de linha de comando [jqp](https://x-cmd.com/install/jqp) oferecem caminhos interativos para explorar o jq.

::: tip
O x-cmd oferece uma solução de exploração interativa de JSON mais poderosa
O `x jq r` deste artigo é uma ferramenta interativa de exploração de dados JSON oferecida pelo x-cmd, construída sobre o `fzf`, com uma experiência de processamento de dados JSON mais intuitiva e eficiente.
:::

## 2. Principais recursos e vantagens do `x jq r`

O objetivo central do `x jq r` é deixar a exploração de dados JSON mais simples, mais rápida e mais eficiente. Isso é alcançado com os seguintes recursos principais:

:::: ul
:::li Exploração interativa
Pule o ciclo de editar e executar: digite ou mude expressões `jq` no `x jq r` e veja a saída na hora — aprendizado e depuração mais rápidos.
:::
:::li Pré-visualização em YAML
O JSON é universal, mas nem sempre fácil de varrer. O `x jq r` renderiza os resultados como YAML via `yq`; dados aninhados muitas vezes são mais rápidos de ler.
:::
:::li Gerenciamento de dependências
Você não precisa pré-instalar `jq`, `yq` ou `fzf`. O `x-cmd` os providencia sob demanda e mantém o espaço ocupado pequeno.
:::
:::li Busca e filtragem difusas
O `fzf` ajuda você a pular para campos ou valores dentro do JSON sem filtragem manual tediosa.
:::
::::

## 3. Fluxo de trabalho do `x jq r`: explorando os dados JSON passo a passo

O fluxo de trabalho do `x jq r` é muito simples e intuitivo:

1. **Entrada de dados:** passe os dados JSON para o comando `x jq r` por um pipe.

   ```bash
   x docker image ls --json | x jq r
   ```

   Esse comando passa a saída JSON do comando `x docker image ls` como entrada para o `x jq r`.

2. **Entrada da expressão:** o `x jq r` abre a interface do `fzf`. Nela, você digita expressões `jq`.

3. **Pré-visualização em tempo real:** conforme você digita expressões `jq`, o `x jq r` as executa em tempo real. Expressões válidas aparecem como YAML no `fzf`; as inválidas mostram dicas de erro. Esse feedback ajuda você a entender as expressões e corrigir os erros rapidamente.

4. **Saída e encerramento:** pressione `Enter` para sair do `fzf`. A expressão `jq` final é impressa no terminal, para você reaproveitá-la em outros comandos ou scripts.

## 4. Demonstração: da lista de imagens Docker à extração de atributos específicos

Vamos demonstrar o uso do `x jq r` com um exemplo concreto:

### 4.1. Obter a lista de imagens Docker

Primeiro, use o comando `x docker image ls --json` para obter a lista JSON das imagens Docker.

```bash
x docker image ls --json
```

Esse comando imprime um array JSON com informações sobre todas as imagens Docker.

### 4.2. Explorar os dados com o `x jq r`

Passe os dados JSON para o `x jq r` por um pipe:

```bash
x docker image ls --json | x jq r
```

Isso abre a interface do `fzf` e exibe os dados JSON das imagens Docker.

### 4.3. Explorar a estrutura do JSON

:::: ul
:::li `.` (raiz)
Digite `.` no `fzf` para ver o documento JSON completo e entender o formato do nível de cima.
:::
:::li `.[]` (itens do array)
Digite `.[]` para percorrer os elementos do array; a UI os percorre um a um.
:::
::::

### 4.4. Extrair atributos específicos

:::: ul
:::li `.[] | .RepoTags` (pipe)
O `.` lê os campos; o `|` encadeia os passos. Esta expressão lista os `RepoTags` de cada imagem.
:::
:::li `.[] | .RepoTags[0]` (índice)
Pega o índice `0` de `RepoTags` para mostrar a primeira tag de cada imagem.
:::
::::

### 4.5. Pré-visualização em tempo real e ajuste

Durante o processo de digitar as expressões `jq`, o `x jq r` exibe os resultados em tempo real, permitindo que você veja na hora o efeito das expressões. Se os resultados não atenderem às expectativas, você pode modificar as expressões a qualquer momento até chegar ao resultado correto.

## 5. Resumo das vantagens: por que escolher o `x jq r`?

:::: ul
:::li Fácil de começar
O feedback interativo reduz a curva de aprendizado do `jq` para quem está começando.
:::
:::li Depuração mais rápida
Veja os resultados enquanto digita, para que os problemas de JSON apareçam sem precisar repetir comandos.
:::
:::li Sem instalações manuais
O `x-cmd` traz o `jq` / `yq` / `fzf` conforme a necessidade, em vez de você configurar versões na mão.
:::
:::li YAML é mais fácil de varrer
Estruturas aninhadas costumam ser mais rápidas de ler em YAML do que só no JSON cru.
:::
::::

## 6. Leitura complementar: outras ferramentas interativas no ecossistema x-cmd

O `x-cmd` também oferece ferramentas de exploração interativa baseadas em `fzf` para o `yq`, o `find`, o `rg` e outros comandos. Essas ferramentas seguem a mesma filosofia de design: simplificar o trabalho na linha de comando e melhorar a experiência. Exemplos:

- **`x yq r`**: exploração interativa de YAML, no mesmo espírito do `x jq r`, para dados YAML.
- **`x find r`**: busca interativa de arquivos, construída sobre `find` e `fzf`.
- **`x rg r`**: busca interativa de código, construída sobre `ripgrep` e `fzf`.

## 7. Extensão: o x-cmd instala automaticamente as dependências jq, yq e fzf sob demanda

:::: ul
:::li Prefere binários locais
Se `jq`, `yq` e `fzf` já estiverem instalados, o `x jq` os usa primeiro.
:::
:::li Alternativa: x-cmd pkg
Quando os binários estão faltando, o `x-cmd` baixa as builds do canal pkg que ele gerencia e depois as executa.
:::
:::li Padrão: sem instalação em todo o sistema
Fora de ambientes como o Termux, o `x-cmd` evita por padrão colocar ferramentas em caminhos do sistema ou alterar o ambiente global. Fixe uma instalação com `x env use jq`, ou escolha uma receita com `x i jq`.
:::
:::li Desde a v0.6.0: gerenciadores de pacotes do sistema
Você pode optar por instalações sob demanda via gerenciador de pacotes do SO (Termux, iSH, Linux em contêiner, Homebrew etc.). Esse caminho exige permissão para instalar software.
:::
::::

::: warning
**Observação sobre permissões:** usar o modo de instalação via gerenciador de pacotes do sistema exige que o usuário atual tenha permissão direta para instalar software.
:::
