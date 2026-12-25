---
url: /pt-pt/mod/ohmyposh.md
---
# x ohmyposh

Oh-my-posh é uma ferramenta multiplataforma para renderizar o teu prompt.

Pode usar a mesma configuração em qualquer lugar, oferecendo uma experiência consistente, independentemente de onde estiveres.

Para um guia detalhado sobre como começar, vê a documentação em https://ohmyposh.dev



O módulo ohmyposh é um melhoramento poderoso para o oh-my-posh, concebido para facilitar a personalização de temas. Permite descarregar pacotes de recursos de temas, simplificando a alternância entre diferentes aspetos.

Este módulo inclui também uma prática funcionalidade de pré-visualização de temas, permitindo pré-visualizar vários temas diretamente na linha de comandos. Isto torna a escolha e a troca de temas muito mais fluida.


::: tip
De momento, a funcionalidade try/untry deste módulo só é compatível com ambientes bash e zsh.
:::

::: tip
Usar o tema do módulo ohmyposh irá substituir a variável POSH_THEME do ambiente atual
:::

::: tip
O tema 1_shell é incompatível com xonsh. Para mais detalhes, consulta github.com/JanDeDobbeleer/oh-my-posh/issues/6282.
:::


## Exemplos

Invoca o comando `x ohmyposh fz` para pré-visualizar interativamente o tema do oh-my-posh

```sh
x ohmyposh
```

Usar o tema montys globalmente

```sh
x ohmyposh use montys
```

Usar globalmente um tema de configuração personalizado

```sh
x ohmyposh use <custom file path>
```

Cancelar o tema atualmente aplicado globalmente

```sh
x ohmyposh unuse
```

Testar o tema agnoster na Shell atual

```sh
x ohmyposh try agnoster
```

Apresentar a configuração do tema atualmente em uso

```sh
x ohmyposh current
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ohmyposh ls](/pt-pt/mod/ohmyposh/ls.md) | Listar todos os temas |
| [x ohmyposh fz](/pt-pt/mod/ohmyposh/fz.md) | Uma lista interativa com pré-visualizações de todos os temas |
| [x ohmyposh which](/pt-pt/mod/ohmyposh/which.md) | Obter o caminho do ficheiro de configuração do tema especificado |
| [x ohmyposh update](/pt-pt/mod/ohmyposh/update.md) | Atualizar todas as configurações e os ficheiros de pré-visualização dos temas |
| [x ohmyposh use](/pt-pt/mod/ohmyposh/use.md) | Aplicar o tema especificado globalmente |
| [x ohmyposh unuse](/pt-pt/mod/ohmyposh/unuse.md) | Cancelar o uso global do tema |
| [x ohmyposh try](/pt-pt/mod/ohmyposh/try.md) | Testar o tema especificado na Shell atual |
| [x ohmyposh untry](/pt-pt/mod/ohmyposh/untry.md) | Cancelar o tema que a Shell atual está a testar |
| [x ohmyposh current](/pt-pt/mod/ohmyposh/current.md) | Apresentar o tema de prompt atualmente em uso |
| [x ohmyposh feature](/pt-pt/mod/ohmyposh/feature.md) | Gerir os recursos do tema atual |
| [x ohmyposh --](/pt-pt/mod/ohmyposh/--.md) | Usar os comandos nativos do oh-my-posh |
