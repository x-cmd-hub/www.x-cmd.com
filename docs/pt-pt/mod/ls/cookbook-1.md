---
url: /pt-pt/mod/ls/cookbook-1.md
---

# x ls - Ver o conteúdo de diretórios ou ficheiros compactados

## Ver o conteúdo do diretório atual

`x ls` oferece uma aplicação interativa que ajuda o utilizador a ver rapidamente o conteúdo do diretório atual ou de um caminho específico, especialmente adequado para os casos em que tu precisas consultar o conteúdo de diretórios com frequência durante a depuração.

```sh
x ls
x ls ~/.x-cmd.root
```

![x ls (1)](/pt-pt/image/mod/ls.1_1.webp)

![x ls (2)](/pt-pt/image/mod/ls.1_2.webp)

Na aplicação interativa:
- Tu podes alternar rapidamente entre diretórios usando atalhos de teclado e ver os ficheiros e as suas informações básicas.
- Depois de selecionar um ficheiro ou diretório e pressionar Enter, um menu rápido de operações do próximo passo é oferecido, como trocar de diretório, excluir ficheiros etc.

## Ver o conteúdo dos diretórios do PATH

Em certos cenários, tu podes precisar ver os diretórios introduzidos pela variável de ambiente PATH do teu sistema para analisar a configuração das variáveis de ambiente ou diagnosticar se os comandos estão a ser executados corretamente.

Executa o comando abaixo para obter uma aplicação interativa que mostra os diretórios introduzidos pela variável de ambiente PATH do teu sistema e o conteúdo deles.

```sh
x ls :path
```

![x ls :path](/pt-pt/image/mod/ls.1_3.webp)

## Ver o conteúdo de ficheiros compactados

`x ls` também oferece uma função para listar rapidamente a estrutura de ficheiros compactados sem extraí-los, útil quando tu precisas conferir o conteúdo de um ficheiro compactado ou confirmar se os ficheiros comprimidos são válidos.

```sh
x ls :/path/<archive-name>.zip
x ls :/path/<archive-name>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/pt-pt/image/mod/ls.1_4.webp)

::: tip
Tem suporte à visualização de formatos de ficheiro compactado comuns como .zip, .tar.gz
:::

---
[Mais] Para saber mais sobre o módulo ls, visita o site oficial do x-cmd - x-cmd.com/mod/ls
