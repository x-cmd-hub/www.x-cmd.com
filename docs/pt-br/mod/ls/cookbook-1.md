---
url: /pt-br/mod/ls/cookbook-1.md
---

# x ls - Ver o conteúdo de diretórios ou arquivos compactados

## Ver o conteúdo do diretório atual

`x ls` oferece um aplicativo interativo que ajuda o usuário a ver rapidamente o conteúdo do diretório atual ou de um caminho específico, especialmente adequado para os casos em que você precisa consultar o conteúdo de diretórios com frequência durante a depuração.

```sh
x ls
x ls ~/.x-cmd.root
```

![x ls (1)](/pt-br/image/mod/ls.1_1.webp)

![x ls (2)](/pt-br/image/mod/ls.1_2.webp)

No aplicativo interativo:
- Você pode alternar rapidamente entre diretórios usando atalhos de teclado e ver os arquivos e suas informações básicas.
- Depois de selecionar um arquivo ou diretório e pressionar Enter, um menu rápido de operações do próximo passo é oferecido, como trocar de diretório, excluir arquivos etc.

## Ver o conteúdo dos diretórios do PATH

Em certos cenários, você pode precisar ver os diretórios introduzidos pela variável de ambiente PATH do seu sistema para analisar a configuração das variáveis de ambiente ou diagnosticar se os comandos estão sendo executados corretamente.

Rode o comando abaixo para obter um aplicativo interativo que mostra os diretórios introduzidos pela variável de ambiente PATH do seu sistema e o conteúdo deles.

```sh
x ls :path
```

![x ls :path](/pt-br/image/mod/ls.1_3.webp)

## Ver o conteúdo de arquivos compactados

`x ls` também oferece uma função para listar rapidamente a estrutura de arquivos compactados sem extraí-los, útil quando você precisa conferir o conteúdo de um arquivo compactado ou confirmar se os arquivos comprimidos são válidos.

```sh
x ls :/path/<archive-name>.zip
x ls :/path/<archive-name>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/pt-br/image/mod/ls.1_4.webp)

::: tip
Suporta a visualização de formatos de arquivo compactado comuns como .zip, .tar.gz
:::

---
[Mais] Para saber mais sobre o módulo ls, visite o site oficial do x-cmd - x-cmd.com/mod/ls
