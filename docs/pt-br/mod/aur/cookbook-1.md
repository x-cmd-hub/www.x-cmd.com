---
url: /pt-br/mod/aur/cookbook-1.md
---

# x aur - Seu assistente de AUR para o Arch Linux

O Arch Linux é conhecido por sua filosofia de "lançamento contínuo" e "contribuição do usuário", e o AUR (Arch User Repository) é o coração dessa filosofia. O AUR hospeda uma enorme coleção de pacotes Contribuídos pela comunidade, permitindo que os usuários acessem facilmente aplicativos que não estão nos repositórios oficiais. No entanto, buscar e navegar pelos pacotes do AUR no terminal normalmente exige consultas manuais e copiar e colar nomes de pacotes — um processo trabalhoso.

O `x aur` foi projetado para resolver esse ponto de atrito. Ele oferece aos usuários do Arch Linux uma interface interativa fluida, combinada com o `fzf` para filtrar e selecionar pacotes de forma intuitiva. Também traz recursos como ver a classificação de pacotes populares, ajudando você a descobrir rapidamente aplicativos de alta qualidade e populares.

## Início rápido: busca interativa de pacotes no AUR

A forma mais comum e intuitiva de usar o `x aur` é rodar o comando diretamente, o que abre uma interface interativa para busca difusa de pacotes.

```sh
# Abrir a interface de busca interativa
x aur
```

<!-- ![aur_app](/pt-br/image/mod/aur.1.webp) -->

Este comando inicia a interface interativa do fzf, mostrando a lista de pacotes à esquerda e as informações de pré-visualização à direita. Você pode fazer busca difusa digitando palavras-chave, usar as setas para cima e para baixo para selecionar pacotes e apertar Enter para confirmar a seleção.

## Ver os detalhes do pacote

Se você já sabe o nome do pacote, use o subcomando `info` para ver as informações detalhadas:

```sh
# Ver os detalhes do x-cmd
x aur info x-cmd
```

<!-- ![aur_info](/pt-br/image/mod/aur.2.webp) -->

Este comando exibe as informações completas do pacote, incluindo nome, versão, descrição, mantenedor, contagem de votos, índice de popularidade, data da última atualização e outros dados relevantes. Essas informações ajudam você a decidir se vale a pena instalar um pacote.

## Navegar pelas listas de pacotes

O subcomando `ls` lista os pacotes do AUR, o que é prático para visualização em lote ou processamento de dados:

```sh
# Exportar no formato TSV para facilitar o processamento por scripts
x aur ls --tsv
```

<!-- ![aur_ls](/pt-br/image/mod/aur.3.webp) -->

A saída no formato TSV é especialmente adequada para análise de dados ou integração com outras ferramentas — você importa os resultados facilmente em planilhas ou os processa adiante.

## Descobrir pacotes populares

Quer encontrar os aplicativos mais populares do AUR? Use o subcomando `top` para ver a classificação dos pacotes populares:

```sh
# Ver os 1000 pacotes mais populares (padrão)
x aur top

# Ver os 200 primeiros
x aur top 200
```

<!-- ![aur_top](/pt-br/image/mod/aur.4.webp) -->

Esse recurso é especialmente útil para descobrir aplicativos de alta qualidade — você encontra rapidamente pacotes de destaque aprovados pela comunidade com base na contagem de votos e na popularidade.

## Atualizar o banco de dados local do AUR

Para garantir que os resultados da busca reflitam o estado mais recente do AUR, você pode atualizar manualmente o banco de dados local:

```sh
# Atualizar a lista de pacotes do AUR
x aur update
```

Na primeira vez que você usa a functionality de busca do `x aur`, o sistema atualiza o banco de dados automaticamente. Os usos seguintes se apoiam no cache local. Rode este comando para atualizar manualmente quando quiser as informações mais recentes dos pacotes.

## Mais informações

Visite nossa página inicial para mais informações: https://x-cmd.com/mod/aur
