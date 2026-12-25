---
url: /pt-pt/mod/aur/cookbook-1.md
---

# x aur - o teu assistente de AUR para o Arch Linux

O Arch Linux é conhecido pela sua filosofia de "lançamento contínuo" e "contribuição do utilizador", e o AUR (Arch User Repository) é o coração dessa filosofia. O AUR aloja uma enorme coleção de pacotes Contribuídos pela comunidade, permitindo que os utilizadores acessem facilmente aplicações que não estão nos repositórios oficiais. No entanto, procurar e navegar pelos pacotes do AUR no terminal normalmente exige consultas manuais e copiar e colar nomes de pacotes — um processo trabalhoso.

O `x aur` foi projetado para resolver esse ponto de atrito. Ele oferece aos utilizadores do Arch Linux uma interface interativa fluida, combinada com o `fzf` para filtrar e selecionar pacotes de forma intuitiva. Também traz recursos como ver a classificação de pacotes populares, ajudando-te a descobrir rapidamente aplicações de alta qualidade e populares.

## Início rápido: pesquisa interativa de pacotes no AUR

A forma mais comum e intuitiva de usar o `x aur` é executar o comando diretamente, o que abre uma interface interativa para pesquisa difusa de pacotes.

```sh
# Abrir a interface de pesquisa interativa
x aur
```

<!-- ![aur_app](/pt-pt/image/mod/aur.1.webp) -->

Este comando inicia a interface interativa do fzf, mostrando a lista de pacotes à esquerda e as informações de pré-visualização à direita. Tu podes fazer pesquisa difusa digitando palavras-chave, usar as setas para cima e para baixo para selecionar pacotes e apertar Enter para confirmar a seleção.

## Ver os detalhes do pacote

Se tu já sabes o nome do pacote, usa o subcomando `info` para ver as informações detalhadas:

```sh
# Ver os detalhes do x-cmd
x aur info x-cmd
```

<!-- ![aur_info](/pt-pt/image/mod/aur.2.webp) -->

Este comando exibe as informações completas do pacote, incluindo nome, versão, descrição, mantenedor, contagem de votos, índice de popularidade, data da última atualização e outros dados relevantes. Essas informações ajudam-te a decidir se vale a pena instalar um pacote.

## Navegar pelas listas de pacotes

O subcomando `ls` lista os pacotes do AUR, o que é prático para visualização em lote ou processamento de dados:

```sh
# Exportar no formato TSV para facilitar o processamento por scripts
x aur ls --tsv
```

<!-- ![aur_ls](/pt-pt/image/mod/aur.3.webp) -->

A saída no formato TSV é especialmente adequada para análise de dados ou integração com outras ferramentas — tu importas os resultados facilmente em folhas de cálculo ou os processa adiante.

## Descobrir pacotes populares

Queres encontrar as aplicações mais populares do AUR? Usa o subcomando `top` para ver a classificação dos pacotes populares:

```sh
# Ver os 1000 pacotes mais populares (predefinição)
x aur top

# Ver os 200 primeiros
x aur top 200
```

<!-- ![aur_top](/pt-pt/image/mod/aur.4.webp) -->

Esse recurso é especialmente útil para descobrir aplicações de alta qualidade — tu encontras rapidamente pacotes de destaque aprovados pela comunidade com base na contagem de votos e na popularidade.

## Atualizar a base de dados local do AUR

Para garantir que os resultados da pesquisa reflitam o estado mais recente do AUR, tu podes atualizar manualmente a base de dados local:

```sh
# Atualizar a lista de pacotes do AUR
x aur update
```

Na primeira vez que tu usas a functionality de pesquisa do `x aur`, o sistema atualiza a base de dados automaticamente. Os usos seguintes apoiam-se na cache local. Executa este comando para atualizar manualmente quando quiser as informações mais recentes dos pacotes.

## Mais informações

Visita nossa página inicial para mais informações: https://x-cmd.com/mod/aur
