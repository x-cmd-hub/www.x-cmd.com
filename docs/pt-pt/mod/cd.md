---
url: /pt-pt/mod/cd.md
---
# x cd

Este módulo é uma versão melhorada do comando `cd`, implementado com Posix shell, awk e find.


::: tip
O ambiente interativo tem um alias predefinido como `alias c='x cd'`
:::


## Exemplos

Mudar de diretório, equivalente ao comando `cd ~/.x-cmd.root`

```sh
c ~/.x-cmd.root
```

Muda para o diretório /bin, lista o conteúdo do diretório e depois volta ao diretório original.

```sh
c /bin ls
```

Voltar ao diretório anterior, equivalente ao comando `cd -`

```sh
c -
```

Abrir a aplicação interativa para pesquisar o caminho no histórico e ir até ele, equivalente ao comando `c ,`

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

Utilização de aliases de caminho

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

O sistema suporta abreviações de caminho. Podes pesquisar caminhos no formato `/u[word]/b[word]` e o sistema redireciona-te.

```sh
c /u/b
```
## Introdução



O `x cd` foi projetado para melhorar o comando `cd`, tornando-se uma **versão melhorada do comando `cd`**. Implementado com shell POSIX e awk, ele oferece uma experiência mais confortável de troca de caminho e recursos avançados poderosos, como localizar rapidamente no histórico os diretórios usados com frequência, definir aliases de caminho para diretórios comuns e muito mais. Ele depende apenas de `grep` e `find`, o que lhe permite funcionar por completo até em ambientes busybox mínimos.



:::info

Como o `cd` é usado com frequência, quando o x-cmd é carregado é definido um alias para o `x cd` como `alias c='x cd'`, de modo que tu só precisas digitar `c` em vez de `x cd`.

:::



## Cinco aprimoramentos para a navegação por caminhos



### 1. Diretórios do histórico -- Diretórios usados com frequência


- Num ambiente interativo (não em execução de script), o módulo `cd` regista os teus diretórios de histórico e oferece sugestões de salto rápido com base neles.
- Basta executar o comando `c` para abrir uma lista interativa de diretórios do histórico, o que torna fácil e conveniente escolher o diretório para onde navegar.
- A lista de diretórios do histórico é armazenada localmente, **registando por defeito apenas os 500 diretórios únicos mais recentes** — na prática, 500 entradas são mais que suficientes para o uso regular (300 já bastariam para mim). Entradas em excesso podem negatively afetar a experiência interativa e a velocidade.
- `c ,{keyword}` permite procurar um diretório que contenha `{keyword}` no teu histórico recente. Se apenas um diretório for encontrado, ele salta direto para ele; se vários forem encontrados, o módulo `cd` oferece uma lista interativa de diretórios do histórico para escolheres.



### 2. Relm -- Aliases de diretório


- `c --relm set {alias} {directory}`: permite que tu definas um alias para um diretório especificado, facilitando a navegação.
- `c :{alias}`: salta para o diretório associado ao alias. O módulo `cd` define um diretório com alias como **relm**, permitindo que tu saltes para o **relm** ou para subdiretórios dentro dele, por exemplo `c :desk/src` salta para o diretório src dentro do ambiente de trabalho do utilizador atual.


- Com base nas características do sistema, o módulo `cd` já oferece aliases para diretórios usados com frequência, como:
  - `c :desk`: o diretório do ambiente de trabalho do utilizador atual;
  - `c :down`: o diretório de downloads do utilizador;
  - `c :`: o diretório onde o shell carregou o x-cmd — útil em IDEs de terminal; por exemplo, se tu abrires um terminal no VS Code, ele inicializa na raiz do projeto, permitindo que tu voltes para lá rapidamente com `c :`;
  - `c :git`: se o diretório atual estiver dentro de uma pasta gerida por git, ele salta para o diretório raiz do .git;
  - E muitos outros, que tu podes ver com o comando `c --relm`.



### 3. Navegação para trás -- Backward


- `c -b [keyword]`: usado para voltar a um diretório pai. Semelhante ao comando `c ,{keyword}`, mas limita o alcance do salto a todos os diretórios pai do diretório atual, o que é adequado para os casos em que o caminho atual é longo e difícil de identificar.
- `c ...`: uma versão mais interativa do comando `c -b`, com o recurso adicional de pré-visualização dos diretórios.
- `c .../{keyword}`: um alias do comando `c -b [keyword]`.



### 4. Recursos experimentais


1. **Exploração para frente**:
    - **Escopo pretendido**: todos os subdiretórios dentro do diretório atual e nos seus dois níveis seguintes.
    - **Motivo do status experimental**: este recurso depende do `find`, que pode causar lentidão no uso interativo quando há muitos ficheiros de diretório. Por isso, o `maxdepth` do `find` é definido como 3. Outras otimizações serão feitas em atualizações futuras do módulo `cd`.




2. **Exploração por abreviação**:
    - **Conceito**: tu podes usar abreviações de caminho, como `c /u/b`, `c /usr/b` e `c /u/bin`, para saltar para o diretório `/usr/bin`.
    - **Processo**: para o comando `c /u/b`, se nenhum caminho `/u/b` for encontrado, o módulo `cd` procura caminhos como `/u[word]/b[word]` (por exemplo, `/usr/bin`). Se apenas um caminho de diretório for encontrado, ele salta direto para ele; se vários forem encontrados, o módulo oferece uma lista interativa para seleção.


3. **Executar comandos ou scripts em diretórios especificados**:
    - **Conceito**: executa comandos ou scripts rapidamente num diretório especificado, sem alterar o diretório atual.
    - Formato do comando: `c {folder} [command]` ou `c [option] [,|:][keyword] [command]`, por exemplo:
      - `c ~/.x-cmd.root ls -lah`: equivalente ao comando `( cd "~/.x-cmd.root"; ls -lah)`.
      - `c :work vim .`: ajuda convenientemente a abrir com `vim` um diretório de trabalho usado com frequência.



### 5. Sobre a ordenação dos diretórios do histórico: LRU em vez de LFU



Resumindo, o módulo `cd` pressupõe que os diretórios do histórico são usados com frequência e adota a estratégia **LRU (Least Recently Used)**, registando apenas quando tu trocas de diretório com os comandos `x cd` ou `c`, e guardando até 500 registos para gerar listas de sugestão de diretórios.



Diferentemente de `z` e `autojump`, o módulo `cd` não usa a frequência (popularidade) na ordenação, dependendo apenas do uso recente. As principais considerações são:
1. Filosofia de design:
    1. Se vários resultados forem encontrados, o utilizador deve refinar os critérios de pesquisa para filtrar o resultado desejado, em vez de calcular ou adivinhar o resultado final.
    2. Acreditamos que apresentar vários resultados lado a lado, sem que a ordem importa, não é pior do que ordenar por "recência de uso" em vez de "frequência de uso".
2. Considerações de desempenho:
    1. **Não queremos introduzir complexidade computacional excessiva**; o módulo `cd` deve **funcionar bem em ambientes com poder de computação limitado**.
    2. A **estratégia LRU atual exige muito pouco cálculo**.
3. Não temos certeza se vale a pena introduzir uma indexação externa de ficheiros mais complexa (dependências de ficheiros) e um desenho mais elaborado (bugs adicionais), e, mais importante, isso envolve questões de privacidade.
4. Atualmente não conseguimos determinar com clareza o posicionamento final do módulo `cd`, nem se introduce estratégias de ordenação mais avançadas seriam benéficas, por isso preferimos uma implementação mais simples e fiável.



Acreditamos que o uso de registos de histórico, da estratégia LRU e da pesquisa interativa deve alcançar resultados satisfatórios. Ainda assim, a equipa do x-cmd continuará a analisar com cuidado os cenários reais de uso e explorando desenhos mais amigáveis no futuro.

## Utilização

```sh
x cd [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cd -b](/pt-pt/mod/cd/-b.md) | Voltar ao diretório pai |
| [x cd -f](/pt-pt/mod/cd/-f.md) | Localizar e ir para um subdiretório |
| [x cd --history](/pt-pt/mod/cd/--history.md) | Gestão do histórico |
| [x cd --relm](/pt-pt/mod/cd/--relm.md) | Gestão de relm |
