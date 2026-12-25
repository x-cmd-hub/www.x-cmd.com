---
url: /pt-pt/mod/pacman/cookbook-1.md
---

# x pacman - Pesquisa e gestão interativa de software, troca de mirror num clique

## Ferramenta de pesquisa interativa de software

O `pacman` é o gestor de pacotes do Arch Linux e das suas distribuições derivadas (como Manjaro, EndeavourOS, ArcoLinux), usado para instalar, atualizar e gerir pacotes de software, com suporte tanto a pacotes binários quanto a pacotes do AUR compilados localmente (com helpers do AUR).

Para melhorar a eficiência da pesquisa e da gestão de software, o `x pacman` oferece uma aplicação interativa baseado em `fzf`, onde tu podes encontrar e ver rapidamente várias ferramentas de software e as suas informações de instalação.

::: tip
Se o `fzf` não estiver instalado no teu ambiente, ao executar o comando `x pacman` o `x-cmd` descarrega e inicia o `fzf` automaticamente — não é preciso pré-instalar o `fzf`
:::

```sh
x pacman
```

![x pacman](/pt-pt/image/mod/pacman.1_1.webp)

![x pacman](/pt-pt/image/mod/pacman.1_2.webp)

Na aplicação interativa, tu podes usar a pesquisa difusa para encontrar ferramentas de software:

::::ul
:::li Janela da esquerda
Exibe os nomes dos pacotes das ferramentas de software
:::

:::li Janela da direita
Exibe informações relacionadas às ferramentas de software, como versão, dependências etc.
:::

:::li Próximos passos
Depois de selecionar o software e pressionar Enter, um menu rápido de operações do próximo passo é oferecido, como instalar ou remover o software
:::
::::

Essa abordagem interativa permite que tu encontres e gere pacotes de software no teu sistema com eficiência, sem precisar memorizar comandos complexos do pacman.

## Troca de mirror do pacman rapidamente

O pacman usa por defeito as fontes de mirror configuradas no sistema, mas mirrors de regiões diferentes podem variar em velocidade e estabilidade.

Para tornar os downloads mais rápidos e estáveis, tu podes usar o comando abaixo para trocar as fontes de mirror. Por exemplo, para definir a fonte de mirror do pacman como o Mirror da Universidade Tsinghua (TUNA):

```sh
x pacman mirror set tuna
```

![x pacman](/pt-pt/image/mod/pacman.1_3.webp)

Depois de executar o comando acima, o `x pacman` atualiza automaticamente o ficheiro de configuração `/etc/pacman.d/mirrorlist` e **atualiza a base de dados de pacotes**.

Além disso, o `x pacman` permite definir múltiplas fontes de mirror, incluindo Alibaba Cloud, University of Science and Technology of China (USTC) etc. tu podes executar o comando `x pacman mirror ls` para ver todas as fontes de mirror disponíveis.

::: tip
Usa `x pacman mirror ls` para ver todas as fontes de mirror disponíveis
:::

---
[Mais] Para saber mais sobre o módulo pacman, visita o site oficial do x-cmd - x-cmd.com/mod/pacman
