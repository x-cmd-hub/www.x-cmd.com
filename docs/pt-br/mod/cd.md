---
url: /pt-br/mod/cd.md
---
# x cd

Este módulo é uma versão aprimorada do comando `cd`, implementado usando Posix shell, awk e find.


::: tip
O ambiente interativo possui um alias padrão definido como `alias c='x cd'`
:::


## Exemplo

Trocar de diretório, equivalente ao comando `cd ~/.x-cmd.root`

```sh
c ~/.x-cmd.root
```

Mude para o diretório /bin, liste o conteúdo do diretório e depois volte ao diretório original.

```sh
c /bin ls
```

Voltar ao diretório anterior, equivalente ao comando `cd -`

```sh
c -
```

Abrir o aplicativo interativo para pesquisar o caminho no histórico e ir até ele, equivalente ao comando `c ,`

```sh
c
```

Localizar no histórico os caminhos que correspondem à palavra-chave e ir até eles

```sh
c ,[keyword]
```

Voltar ao diretório pai que corresponde à palavra-chave

```sh
c -b [keyword]
```

Localizar e ir para o subdiretório que corresponde à palavra-chave

```sh
c -f [keyword]
```

Usando aliases de caminho

```sh
c :<relm name>/src
```

Listar os aliases de caminho configurados

```sh
c -r ls
```

Executar o comando `ls -lah` dentro do diretório especificado (sem mudar o diretório atual).

```sh
c ~/.x-cmd.root ls -lah
```

Abrir o diretório pai interativamente e selecionar para onde ir

```sh
c ...
```

O sistema suporta abreviações de caminho. Você pode pesquisar caminhos no formato `/u[word]/b[word]` e o sistema redirecionará você.

```sh
c /u/b
```
## Introdução



O `x cd` foi projetado para aprimorar o comando `cd`, tornando-se uma **versão aprimorada do comando `cd`**. Implementado com shell POSIX e awk, ele oferece uma experiência mais confortável de troca de caminho e recursos avançados poderosos, como localizar rapidamente no histórico os diretórios usados com frequência, definir aliases de caminho para diretórios comuns e muito mais. Ele depende apenas de `grep` e `find`, o que lhe permite funcionar por completo até em ambientes busybox mínimos.



:::info

Como o `cd` é usado com frequência, quando o x-cmd é carregado é definido um alias para o `x cd` como `alias c='x cd'`, de modo que você só precisa digitar `c` em vez de `x cd`.

:::



## Cinco aprimoramentos para a navegação por caminhos



### 1. Diretórios do histórico -- Diretórios usados com frequência


- Em um ambiente interativo (não em execução de script), o módulo `cd` registra seus diretórios de histórico e oferece sugestões de salto rápido com base neles.
- Basta rodar o comando `c` para abrir uma lista interativa de diretórios do histórico, o que torna fácil e conveniente escolher o diretório para onde navegar.
- A lista de diretórios do histórico é armazenada localmente, **registrando por padrão apenas os 500 diretórios únicos mais recentes** — na prática, 500 entradas são mais que suficientes para o uso regular (300 já bastariam para mim). Entradas em excesso podem negatively afetar a experiência interativa e a velocidade.
- `c ,{keyword}` permite buscar um diretório que contenha `{keyword}` no seu histórico recente. Se apenas um diretório for encontrado, ele salta direto para ele; se vários forem encontrados, o módulo `cd` oferece uma lista interativa de diretórios do histórico para você escolher.



### 2. Relm -- Aliases de diretório


- `c --relm set {alias} {directory}`: permite que você defina um alias para um diretório especificado, facilitando a navegação.
- `c :{alias}`: salta para o diretório associado ao alias. O módulo `cd` define um diretório com alias como **relm**, permitindo que você salte para o **relm** ou para subdiretórios dentro dele, por exemplo `c :desk/src` salta para o diretório src dentro da área de trabalho do usuário atual.


- Com base nas características do sistema, o módulo `cd` já oferece aliases para diretórios usados com frequência, como:
  - `c :desk`: o diretório da área de trabalho do usuário atual;
  - `c :down`: o diretório de downloads do usuário;
  - `c :`: o diretório onde o shell carregou o x-cmd — útil em IDEs de terminal; por exemplo, se você abrir um terminal no VS Code, ele inicializa na raiz do projeto, permitindo que você volte para lá rapidamente com `c :`;
  - `c :git`: se o diretório atual estiver dentro de uma pasta gerenciada por git, ele salta para o diretório raiz do .git;
  - E muitos outros, que você pode ver com o comando `c --relm`.



### 3. Navegação para trás -- Backward


- `c -b [keyword]`: usado para voltar a um diretório pai. Semelhante ao comando `c ,{keyword}`, mas limita o alcance do salto a todos os diretórios pai do diretório atual, o que é adequado para os casos em que o caminho atual é longo e difícil de identificar.
- `c ...`: uma versão mais interativa do comando `c -b`, com o recurso adicional de pré-visualização dos diretórios.
- `c .../{keyword}`: um alias do comando `c -b [keyword]`.



### 4. Recursos experimentais


1. **Exploração para frente**:
    - **Escopo pretendido**: todos os subdiretórios dentro do diretório atual e nos seus dois níveis seguintes.
    - **Motivo do status experimental**: este recurso depende do `find`, que pode causar lentidão no uso interativo quando há muitos arquivos de diretório. Por isso, o `maxdepth` do `find` é definido como 3. Outras otimizações serão feitas em atualizações futuras do módulo `cd`.




2. **Exploração por abreviação**:
    - **Conceito**: você pode usar abreviações de caminho, como `c /u/b`, `c /usr/b` e `c /u/bin`, para saltar para o diretório `/usr/bin`.
    - **Processo**: para o comando `c /u/b`, se nenhum caminho `/u/b` for encontrado, o módulo `cd` busca caminhos como `/u[word]/b[word]` (por exemplo, `/usr/bin`). Se apenas um caminho de diretório for encontrado, ele salta direto para ele; se vários forem encontrados, o módulo oferece uma lista interativa para seleção.


3. **Executar comandos ou scripts em diretórios especificados**:
    - **Conceito**: rode comandos ou scripts rapidamente em um diretório especificado, sem alterar o diretório atual.
    - Formato do comando: `c {folder} [command]` ou `c [option] [,|:][keyword] [command]`, por exemplo:
      - `c ~/.x-cmd.root ls -lah`: equivalente ao comando `( cd "~/.x-cmd.root"; ls -lah)`.
      - `c :work vim .`: ajuda convenientemente a abrir com `vim` um diretório de trabalho usado com frequência.



### 5. Sobre a ordenação dos diretórios do histórico: LRU em vez de LFU



Resumindo, o módulo `cd` pressupõe que os diretórios do histórico são usados com frequência e adota a estratégia **LRU (Least Recently Used)**, registrando apenas quando você troca de diretório com os comandos `x cd` ou `c`, e guardando até 500 registros para gerar listas de sugestão de diretórios.



Diferentemente de `z` e `autojump`, o módulo `cd` não usa a frequência (popularidade) na ordenação, dependendo apenas do uso recente. As principais considerações são:
1. Filosofia de design:
    1. Se vários resultados forem encontrados, o usuário deve refinar os critérios de busca para filtrar o resultado desejado, em vez de calcular ou adivinhar o resultado final.
    2. Acreditamos que apresentar vários resultados lado a lado, sem que a ordem importe, não é pior do que ordenar por "recência de uso" em vez de "frequência de uso".
2. Considerações de desempenho:
    1. **Não queremos introduzir complexidade computacional excessiva**; o módulo `cd` deve **funcionar bem em ambientes com poder de computação limitado**.
    2. A **estratégia LRU atual exige muito pouco cálculo**.
3. Não temos certeza se vale a pena introduzir uma indexação externa de arquivos mais complexa (dependências de arquivos) e um desenho mais elaborado (bugs adicionais), e, mais importante, isso envolve questões de privacidade.
4. Atualmente não conseguimos determinar com clareza o posicionamento final do módulo `cd`, nem se introduce estratégias de ordenação mais avançadas seriam benéficas, por isso preferimos uma implementação mais simples e confiável.



Acreditamos que o uso de registros de histórico, da estratégia LRU e da busca interativa deve alcançar resultados satisfatórios. Ainda assim, a equipe do x-cmd continuará analisando com cuidado os cenários reais de uso e explorando desenhos mais amigáveis no futuro.

## Uso

```sh
x cd [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cd -b](/pt-br/mod/cd/-b.md) | Voltar ao diretório pai |
| [x cd -f](/pt-br/mod/cd/-f.md) | Localizar e ir para um subdiretório |
| [x cd --history](/pt-br/mod/cd/--history.md) | Gerenciamento de histórico |
| [x cd --relm](/pt-br/mod/cd/--relm.md) | Gerenciamento de relm |
