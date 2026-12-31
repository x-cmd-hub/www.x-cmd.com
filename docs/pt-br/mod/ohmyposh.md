---
url: /pt-br/mod/ohmyposh.md
---
# x ohmyposh

Oh-my-posh é uma ferramenta multiplataforma para renderizar o seu prompt.

Ela pode usar a mesma configuração em qualquer lugar, oferecendo uma experiência consistente, independentemente de onde você estiver.

Para um guia detalhado sobre como começar, veja a documentação em https://ohmyposh.dev



O módulo ohmyposh é um aprimoramento poderoso para o oh-my-posh, projetado para facilitar a personalização de temas. Ele permite baixar pacotes de recursos de temas, simplificando a troca entre diferentes aparências.

Este módulo também inclui um prático recurso de pré-visualização de temas, permitindo pré-visualizar vários temas diretamente na linha de comando. Isso torna a escolha e a troca de temas muito mais suave.


::: tip
O recurso try/untry deste módulo só é compatível com ambientes bash e zsh no momento.
:::

::: tip
Usar o tema do módulo ohmyposh substituirá a variável POSH_THEME do ambiente atual
:::

::: tip
O tema 1_shell é incompatível com xonsh. Para mais detalhes, consulte github.com/JanDeDobbeleer/oh-my-posh/issues/6282.
:::


## Exemplo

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

Testar o tema agnoster nesta Shell atual

```sh
x ohmyposh try agnoster
```

Exibir a configuração do tema atualmente em uso

```sh
x ohmyposh current
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ohmyposh ls](/pt-br/mod/ohmyposh/ls.md) | Listar todos os temas |
| [x ohmyposh fz](/pt-br/mod/ohmyposh/fz.md) | Uma lista interativa com prévias de todos os temas |
| [x ohmyposh which](/pt-br/mod/ohmyposh/which.md) | Obter o caminho do arquivo de configuração do tema especificado |
| [x ohmyposh update](/pt-br/mod/ohmyposh/update.md) | Atualizar todas as configurações e os arquivos de pré-visualização dos temas |
| [x ohmyposh use](/pt-br/mod/ohmyposh/use.md) | Aplicar o tema especificado globalmente |
| [x ohmyposh unuse](/pt-br/mod/ohmyposh/unuse.md) | Cancelar o uso global do tema |
| [x ohmyposh try](/pt-br/mod/ohmyposh/try.md) | Testar o tema especificado nesta Shell atual |
| [x ohmyposh untry](/pt-br/mod/ohmyposh/untry.md) | Cancelar o tema que a Shell atual está testando |
| [x ohmyposh current](/pt-br/mod/ohmyposh/current.md) | Exibir o tema de prompt atualmente em uso |
| [x ohmyposh feature](/pt-br/mod/ohmyposh/feature.md) | Gerenciar os recursos do tema atual |
| [x ohmyposh --](/pt-br/mod/ohmyposh/--.md) | Usar os comandos nativos do oh-my-posh |
