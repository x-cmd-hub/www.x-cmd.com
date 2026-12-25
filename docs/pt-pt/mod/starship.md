---
url: /pt-pt/mod/starship.md
---
# x starship

Starship é um prompt minimalista, extremamente rápido e infinitamente personalizável para qualquer shell!

Para um guia detalhado sobre como começar, consulta a documentação em https://starship.rs



O módulo starship é um módulo melhorado concebido para o Starship, que permite aos utilizadores mudar de tema com um único comando.

Este módulo também inclui uma funcionalidade de pré-visualização que permite pré-visualizar diferentes temas diretamente na linha de comandos, simplificando o processo de seleção e mudança de temas.


::: tip
A funcionalidade try/untry deste módulo é atualmente compatível apenas com ambientes bash e zsh.
:::

::: tip
Usar o tema do módulo starship substituirá a variável STARSHIP_CONFIG do ambiente atual
:::


## Exemplos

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

Experimentar o tema 'pastel-powerline' nesta shell atual

```sh
x starship try pastel-powerline
```

Ver as configurações do tema atualmente em uso

```sh
x starship current
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x starship ls](/pt-pt/mod/starship/ls.md) | Listar todos os temas |
| [x starship fz](/pt-pt/mod/starship/fz.md) | Uma lista interativa com pré-visualizações de todos os temas |
| [x starship which](/pt-pt/mod/starship/which.md) | Obter o caminho do ficheiro de configuração do tema especificado |
| [x starship update](/pt-pt/mod/starship/update.md) | Atualizar todas as configurações de temas e os ficheiros de pré-visualização |
| [x starship use](/pt-pt/mod/starship/use.md) | Aplicar o tema especificado globalmente |
| [x starship unuse](/pt-pt/mod/starship/unuse.md) | Deixar de usar o tema globalmente |
| [x starship try](/pt-pt/mod/starship/try.md) | Experimentar o tema especificado nesta shell atual |
| [x starship untry](/pt-pt/mod/starship/untry.md) | Cancelar o tema que a shell atual está a experimentar |
| [x starship current](/pt-pt/mod/starship/current.md) | Mostrar o tema de prompt atualmente em uso |
| [x starship feature](/pt-pt/mod/starship/feature.md) | Gerir os recursos do tema atual |
| [x starship --](/pt-pt/mod/starship/--.md) | Usar os comandos nativos do starship |
