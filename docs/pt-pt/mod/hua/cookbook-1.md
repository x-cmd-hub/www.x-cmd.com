---
url: /pt-pt/mod/hua/cookbook-1.md
---

# x hua - a tua biblioteca de clássicos chineses de bolso

Na era digital, como apreciar com facilidade os tesouros da literatura clássica chinesa? O comando `x hua` abre uma porta para o mundo da sabedoria antiga e da beleza poética. É mais do que um comando — é como uma sala de estudo portátil, que te deixa percorrer facilmente clássicos atemporais como o *Classic of Poetry*, o *Chu Ci* e os *Three Hundred Tang Poems* direto no teu terminal. Para quem ama a cultura chinesa e a linha de comandos, esta é sem dúvida uma ferramenta que vale explorar.

::: tip
Executa `x hua` direto para entrar na interface de seleção dos clássicos
:::

## Começo num clique: visão geral dos clássicos culturais chineses

Quando tu encontras o `x hua` pela primeira vez, o jeito mais direto de usá-lo é rodá-lo sem nenhum parâmetro:

```sh
x hua
```

![hua_1](/pt-pt/image/mod/hua_1.webp)

Depois de executar, aparece uma interface clara de seleção de texto, listando muitos títulos clássicos conhecidos:

* `sj`: *Classic of Poetry* (shījīng)
* `cc`: *Chu Ci* (chǔcí)
* `ts`: *Three Hundred Tang Poems* (tángshī sānbǎi shǒu)
* `sc`: *Three Hundred Song Words* (sòngcí sānbǎi shǒu)
* `qjs`: *Poems of a Thousand Families* (qiānjiā shī)
* `dx`: *Da Xue* (dàxué)
* `zy`: *Doctrine of the Mean* (zhōngyōng)
* `ly`: *The Analects* (lúnyǔ)
* `mz`: *Mencius* (mèngzǐ)
* `gwgz`: *Guwen Guanzhi* (gǔwén guānzhǐ)
* `caocao`: *Cao Cao's Poems* (cáocāo shījí)

Tu podes usar as setas para cima e para baixo para navegar na lista e pressionar Enter para selecionar e entrar na interface de leitura do clássico correspondente.

Depois de selecionar um clássico que te interessa, como *The Analects*, pressiona Enter. Aí tu entras numa poderosa interface de seleção interativa. Graças à integração do `fzf`, tu fazes pesquisas difusas rápidas.
Nessa interface:

::::ul
:::li Lado esquerdo
Exibe a lista de capítulos do clássico. Tu podes digitar palavras-chave direto (como o autor "Li Bai" ou o título "Quiet Night Thoughts") para filtrar a lista em tempo real
:::

:::li Lado direito
Exibe de forma sincronizada uma pré-visualização do conteúdo do capítulo sob o teu cursor, o que permite navegar rápido antes de escolher e melhora bastante a eficiência da pesquisa
:::
::::

![hua_2](/pt-pt/image/mod/hua_2.webp)

Quando encontrares o capítulo que quer, pressiona Enter de novo para confirmar.
O texto completo do capítulo é impresso por inteiro e com clareza na interface do teu terminal, para saboreares. Da seleção do clássico à leitura do texto completo, todo o processo flui de forma suave e sem atrito.

![hua_3](/pt-pt/image/mod/hua_3.webp)

## Cheio de poesia: explorar os Three Hundred Tang Poems

Se tu tens uma afeição especial pela poesia da dinastia Tang e queres aceder direto os *Three Hundred Tang Poems*, o `x hua` oferece um caminho prático. É só digitar:

```sh
x hua ts
```

![hua_4](/pt-pt/image/mod/hua_4.webp)

::: tip
Aqui o `ts` é a abreviação de `tangshi300` (Three Hundred Tang Poems)
:::

Depois de executar o comando, tu pulas o menu principal e entras direto na interface de seleção de capítulos dedicada aos *Three Hundred Tang Poems*.

Tu podes digitar palavras-chave direto (como títulos de poemas, nomes de autores ou trechos de versos) para fazer uma pesquisa difusa, e o `fzf` filtra os resultados correspondentes em tempo real. O lado direito costuma ter uma janela de pré-visualização mostrando o conteúdo completo do poema selecionado em tempo real. Depois de encontrar o poema desejado, pressiona Enter para ler o poema inteiro com clareza no terminal.

## Rima das ci: saborear os Three Hundred Song Words

De forma parecida com consultar a poesia Tang, se quiseres saborear a graça e a ousadia das ci, usa o comando a seguir:

```sh
x hua sc
```

![hua_5](/pt-pt/image/mod/hua_5.webp)

O `sc` é a abreviação de `songci300` (Three Hundred Song Words). Da mesma forma, isso abre uma interface interativa movida pelo `fzf`, permitindo percorrer e procurar com eficiência pelas obras dos *Three Hundred Song Words*.

O layout da interface e os métodos de operação são basicamente os mesmos da interface de consulta dos *Three Hundred Tang Poems*, incluindo informações como padrões de tune, autores e pré-visualizações de conteúdo. Tu localizas rápido o "The Great River Flows East" de Su Shi ou o "Seeking, Seeking" de Li Qingzhao por meio de palavras-chave.

## Dicas avançadas: ajustar a experiência de leitura com flexibilidade

Ao usar a interface interativa do `fzf` (como na leitura da poesia Tang e Song), o `x hua` também oferece uma dica muito útil para otimizar a tua experiência de leitura:

::::ul
:::li `Ctrl-r`: alterna o layout da janela de pré-visualização
Este atalho permite alternar entre diferentes modos de pré-visualização, como mover a janela de pré-visualização da direita para baixo, ou escondê-la temporariamente para focar mais na lista. É muito útil para diferentes tamanhos de janela de terminal ou preferências pessoais
:::
::::

![hua_6](/pt-pt/image/mod/hua_6.webp)

O `x hua` condensa os profundos clássicos chineses numa pequena linha de comandos. Com a conveniência das ferramentas de CLI modernas, ele torna a leitura e a pesquisa da literatura clássica mais eficientes e agradáveis do que nunca. Querendo apenas consultar um verso rapidamente ou saborear um clássico de forma sistemática, o `x hua` pode ser o teu assistente cultural capaz. Começa agora a tua viagem cultural pela linha de comandos!
