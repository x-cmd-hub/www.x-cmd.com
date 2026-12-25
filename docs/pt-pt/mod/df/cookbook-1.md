---
url: /pt-pt/mod/df/cookbook-1.md
---

# x df - o teu mestre da gestão de espaço em disco

Na administração diária de sistemas Linux ou macOS, o comando `df` (disk free) é o nosso assistente de sempre para conferir o uso de espaço em disco do sistema de ficheiros. Só que, às vezes, não queremos saber apenas quanto espaço está em uso, mas também entender os atributos de montagem dessas partições. O comando `x df` entra em cena — ele combina de forma esperta a saída do comando tradicional `df` com a do comando `mount`, oferecendo uma visão das informações de disco mais completa e legível.

O `x df` não só melhora a exibição das informações, como também oferece vários formatos de saída: aplicações TUI interativos, CSV e TSV, além da saída bruta do `df`. Vamos explorar juntos os seus recursos poderosos!

## Experiência padrão inteligente: `x df`

Quando tu executas `x df` direto, ele mostra o seu lado "inteligente":

:::: ul
::: li **A saída predefinida é uma TUI**
Abre uma TUI interativa para navegar pelas partições: sistema de ficheiros, tipo, tamanhos, uso, **Mounted_path**, **Mounted_attr** e mais.
:::
::: li **A saída é redirecionada ou encaminhada**
Assume TSV por defeito, para uso em scripts e processamento de texto posterior.
:::
::::

```sh
x df
```

O grande diferencial deste comando é que ele não é apenas um wrapper simples do `df`. Ele ainda executa o comando `mount`, faz o parse da saída e acrescenta de forma clara ao resultado as opções de montagem (como `rw`, `noatime`, `nodiratime` etc.) de cada partição, dando-te uma visão precisa das características de cada partição.

![df.1_1](/pt-pt/image/mod/df.1_1.webp)

::: tip
**Descrição dos cabeçalhos:**
Em diferentes sistemas operativos, os cabeçalhos impressos pelo `x df` variam um pouco para se adaptarem às características dos respetivos comandos `df`:

- **Linux / Windows:** `Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr`
- **macOS:** `Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr`
:::

## Saída em formato CSV: `x df --csv`

Para quem precisa de importar as informações de disco para folhas de cálculo (como Excel, Google Sheets, LibreOffice Calc) ou usá-las como entrada de outros programas de processamento de dados, o formato CSV (Comma-Separated Values) é sem dúvida a melhor escolha.

Com o comando `x df --csv`, tu obténs facilmente as informações das partições de disco separadas por vírgula. Cada linha representa uma partição, os campos são separados por vírgulas e incluem os atributos de montagem adicionais fornecidos pelo comando `mount`.

```sh
x df --csv
```

![df.1_2](/pt-pt/image/mod/df.1_2.webp)

Isso torna a análise de dados e a geração de relatórios absurdamente simples.

## Saída em formato TSV: `x df --tsv`

O formato TSV (Tab-Separated Values) é outro formato popular de troca de dados em texto simples, especialmente estimado em ferramentas e scripts de linha de comandos, já que costuma lidar melhor com valores de campo que contêm vírgulas.

O comando `x df --tsv` imprime as informações de disco separadas por tabulações. Como mencionado antes, esse também é o formato predefinido quando o `x df` escreve em ambientes sem terminal.

```sh
x df --tsv
```

![df.1_3](/pt-pt/image/mod/df.1_3.webp)

Esse formato é muito adequado para o processamento posterior com ferramentas Unix padrão como `awk`, `cut`, `sort` etc.

## Saída de dados brutos: `x df --raw`

Às vezes tu precisas da saída mais crua possível do comando `df` do sistema, mas queres que ela tenha alguma organização básica, como estar ordenada pelo nome do sistema de ficheiros. A opção `x df --raw` existe para isso.

Ela executa o comando `df` nativo do sistema (no Linux costuma ser `df -aTh`, no macOS é `df -aYkh`, a não ser que tu uses a opção `--numeric`) e depois ordena a saída (exceto a linha do cabeçalho).

```sh
x df --raw
```

![df.1_4](/pt-pt/image/mod/df.1_4.webp)

Essa opção entrega uma saída `df` básica, limpa e ordenada, prática para análises personalizadas ou só para dar uma olhada rápida nos dados brutos.

---

O `x df` amplia muito a nossa capacidade de ver e gerir o espaço em disco, integrando as informações do `df` e do `mount` e oferecendo opções de saída flexíveis. Seja para exploração interativa, automação com scripts ou importação para análise, o `x df` traz soluções convenientes e eficientes. Experimenta agora e vê a praticidade que ele traz!
