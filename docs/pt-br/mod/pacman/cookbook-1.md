---
url: /pt-br/mod/pacman/cookbook-1.md
---

# x pacman - Busca e gestão interativa de softwares, troca de mirror em um clique

## Ferramenta de busca interativa de softwares

O `pacman` é o gerenciador de pacotes do Arch Linux e de suas distribuições derivadas (como Manjaro, EndeavourOS, ArcoLinux), usado para instalar, atualizar e gerenciar pacotes de software, com suporte tanto a pacotes binários quanto a pacotes do AUR compilados localmente (com helpers do AUR).

Para melhorar a eficiência da busca e da gestão de softwares, o `x pacman` oferece um aplicativo interativo baseado em `fzf`, onde você pode encontrar e ver rapidamente várias ferramentas de software e suas informações de instalação.

::: tip
Se o `fzf` não estiver instalado no seu ambiente, ao executar o comando `x pacman` o `x-cmd` baixa e inicia o `fzf` automaticamente — não é preciso pré-instalar o `fzf`
:::

```sh
x pacman
```

![x pacman](/pt-br/image/mod/pacman.1_1.webp)

![x pacman](/pt-br/image/mod/pacman.1_2.webp)

No aplicativo interativo, você pode usar a busca difusa para encontrar ferramentas de software:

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

Essa abordagem interativa permite que você encontre e gerencie pacotes de software no seu sistema com eficiência, sem precisar memorizar comandos complexos do pacman.

## Troque de mirror do pacman rapidamente

O pacman usa por padrão as fontes de mirror configuradas no sistema, mas mirrors de regiões diferentes podem variar em velocidade e estabilidade.

Para tornar os downloads mais rápidos e estáveis, você pode usar o comando abaixo para trocar as fontes de mirror. Por exemplo, para definir a fonte de mirror do pacman como o Mirror da Universidade Tsinghua (TUNA):

```sh
x pacman mirror set tuna
```

![x pacman](/pt-br/image/mod/pacman.1_3.webp)

Depois de rodar o comando acima, o `x pacman` atualiza automaticamente o arquivo de configuração `/etc/pacman.d/mirrorlist` e **atualiza o banco de dados de pacotes**.

Além disso, o `x pacman` permite definir múltiplas fontes de mirror, incluindo Alibaba Cloud, University of Science and Technology of China (USTC) etc. Você pode rodar o comando `x pacman mirror ls` para ver todas as fontes de mirror disponíveis.

::: tip
Use `x pacman mirror ls` para ver todas as fontes de mirror disponíveis
:::

---
[Mais] Para saber mais sobre o módulo pacman, visite o site oficial do x-cmd - x-cmd.com/mod/pacman
