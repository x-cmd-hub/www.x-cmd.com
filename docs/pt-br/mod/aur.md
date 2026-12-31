---
url: /pt-br/mod/aur.md
---
# x aur

`x aur` é uma ferramenta auxiliar do AUR projetada para usuários do Arch Linux. Ela combina com o fzf para fornecer uma interface de usuário interativa e fluida, permitindo que os usuários filtrem e selecionem pacotes de forma intuitiva.

Além disso, oferece recursos para ver classificações de pacotes populares (top) e analisar a popularidade dos pacotes (stat), ajudando a localizar rapidamente aplicativos de alta qualidade e populares no AUR.

## Exemplo

Pesquisar e ver listas de pacotes interativamente usando fzf, equivalente a 'x aur fz'

```sh
x aur
```

Ver os detalhes do pacote 'x-cmd'

```sh
x aur info x-cmd
```

Ver os 200 aplicativos mais populares no AUR

```sh
x aur top 200
```

Listar pacotes no formato TSV (Valores Separados por Tabulação)

```sh
x aur ls --csv
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x aur fz](/pt-br/mod/aur/fz.md) | Pesquisar e ver listas de pacotes interativamente usando fzf |
| [x aur info](/pt-br/mod/aur/info.md) | Ver informações detalhadas sobre um pacote |
| [x aur ls](/pt-br/mod/aur/ls.md) | Ver a lista de pacotes |
| [x aur top](/pt-br/mod/aur/top.md) | Listar os pacotes mais populares (exibe 1000 por padrão) |
| [x aur update](/pt-br/mod/aur/update.md) | Atualizar a lista de pacotes do AUR |
| [x aur stat](/pt-br/mod/aur/stat.md) | Analisar e exibir a distribuição da popularidade dos pacotes do AUR por intervalos, incluindo o valor mais popular e o número de pacotes dentro de cada intervalo |
