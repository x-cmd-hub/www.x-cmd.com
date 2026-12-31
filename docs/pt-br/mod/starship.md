---
url: /pt-br/mod/starship.md
---
# x starship

Starship é um prompt minimalista, extremamente rápido e infinitamente personalizável para qualquer shell!

Para um guia detalhado sobre como começar, consulte a documentação em https://starship.rs



O módulo starship é um módulo aprimorado projetado para o Starship, permitindo que os usuários troquem de tema com um único comando.

Este módulo também inclui um recurso de pré-visualização que permite pré-visualizar diferentes temas diretamente na linha de comando, simplificando o processo de seleção e troca de temas.


::: tip
O recurso try/untry deste módulo é atualmente compatível apenas com ambientes bash e zsh.
:::

::: tip
Usar o tema do módulo starship substituirá a variável STARSHIP_CONFIG do ambiente atual
:::


## Exemplo

Invocar o comando `x starship fz` para pré-visualizar interativamente o tema do starship

```sh
x starship
```

Usar o tema 'gruvbox-rainbow' globalmente

```sh
x starship use gruvbox-rainbow
```

Usar globalmente um tema com configuração personalizada

```sh
x starship use path/to/custom.toml
```

Deixar de usar o tema globalmente

```sh
x starship unuse
```

Tentar usar o tema 'pastel-powerline' neste shell atual

```sh
x starship try pastel-powerline
```

Ver as configurações do tema atualmente em uso

```sh
x starship current
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x starship ls](/pt-br/mod/starship/ls.md) | Listar todos os temas |
| [x starship fz](/pt-br/mod/starship/fz.md) | Uma lista interativa com pré-visualizações de todos os temas |
| [x starship which](/pt-br/mod/starship/which.md) | Obter o caminho do arquivo de configuração do tema especificado |
| [x starship update](/pt-br/mod/starship/update.md) | Atualizar todas as configurações de tema e os arquivos de pré-visualização |
| [x starship use](/pt-br/mod/starship/use.md) | Aplicar o tema especificado globalmente |
| [x starship unuse](/pt-br/mod/starship/unuse.md) | Deixar de usar o tema globalmente |
| [x starship try](/pt-br/mod/starship/try.md) | Tentar usar o tema especificado neste shell atual |
| [x starship untry](/pt-br/mod/starship/untry.md) | Cancelar o tema que o shell atual está tentando usar |
| [x starship current](/pt-br/mod/starship/current.md) | Mostrar o tema de prompt atualmente em uso |
| [x starship feature](/pt-br/mod/starship/feature.md) | Gerenciar os recursos do tema atual |
| [x starship --](/pt-br/mod/starship/--.md) | Usar os comandos nativos do starship |
