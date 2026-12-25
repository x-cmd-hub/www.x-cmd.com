---
url: /pt-pt/mod/aur.md
---
# x aur

`x aur` é uma ferramenta auxiliar do AUR concebida para utilizadores do Arch Linux. Combina-se com o fzf para disponibilizar uma interface de utilizador interativa e fluida, permitindo aos utilizadores filtrar e selecionar pacotes de forma intuitiva.

Além disso, oferece funcionalidades para ver rankings de pacotes populares (top) e analisar a popularidade dos pacotes (stat), ajudando a localizar rapidamente aplicações de alta qualidade e populares no AUR.

## Exemplos

Pesquisar e ver listas de pacotes interativamente com fzf, equivalente a 'x aur fz'

```sh
x aur
```

Ver os detalhes do pacote 'x-cmd'

```sh
x aur info x-cmd
```

Ver as 200 aplicações mais populares no AUR

```sh
x aur top 200
```

Listar pacotes no formato TSV (Valores Separados por Tabulações)

```sh
x aur ls --csv
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x aur fz](/pt-pt/mod/aur/fz.md) | Pesquisar e ver listas de pacotes interativamente com fzf |
| [x aur info](/pt-pt/mod/aur/info.md) | Ver informações detalhadas sobre um pacote |
| [x aur ls](/pt-pt/mod/aur/ls.md) | Ver a lista de pacotes |
| [x aur top](/pt-pt/mod/aur/top.md) | Listar os pacotes mais populares (mostra 1000 por predefinição) |
| [x aur update](/pt-pt/mod/aur/update.md) | Atualizar a lista de pacotes do AUR |
| [x aur stat](/pt-pt/mod/aur/stat.md) | Analisar e mostrar a distribuição da popularidade dos pacotes do AUR por intervalos, incluindo o valor mais popular e o número de pacotes em cada intervalo |
