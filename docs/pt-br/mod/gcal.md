---
url: /pt-br/mod/gcal.md
---
# x gcal

Este módulo de melhoria fornece um wrapper em torno do GNU gcal para simplificar a configuração e a personalização do comportamento, estendendo ainda mais sua funcionalidade.

## Exemplo

Iniciar a configuração interativa para definir o código do país e o formato do calendário

```sh
x gcal --init
```

Imprimir o calendário deste mês.

```sh
x gcal
```

Imprimir um calendário de 2025.

```sh
x gcal 2025
```

Listar todos os códigos de país suportados para os feriados

```sh
x gcal cc
```

Configurar o calendário para usar os feriados oficiais da China

```sh
x gcal --cfg cc=CN
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gcal -hh](/pt-br/mod/gcal/-hh.md) | Exibir o texto de ajuda estendido e sair do programa |
| [x gcal -L](/pt-br/mod/gcal/-L.md) | Exibir a licença do software e sair do programa |
| [x gcal -V](/pt-br/mod/gcal/-V.md) | Exibir as informações de versão e sair do programa |
| [x gcal -p](/pt-br/mod/gcal/-p.md) | Direcionar a saída através do paginador externo `less` |
| [x gcal init](/pt-br/mod/gcal/init.md) | Inicializar a configuração no modo interativo |
| [x gcal cfg](/pt-br/mod/gcal/cfg.md) | Gerenciar arquivos de configuração e preferências, como o código do país e o tipo de calendário |
| [x gcal cur](/pt-br/mod/gcal/cur.md) | Gerenciamento dos valores padrão da sessão atual |
| [x gcal cc](/pt-br/mod/gcal/cc.md) | Mostrar os códigos de país suportados para a configuração de feriados |
| [x gcal --runmain](/pt-br/mod/gcal/--runmain.md) | Executar diretamente o comando gcal (o gcal instalado no sistema será usado primeiro; caso contrário, será usado o gcal fornecido pelo pixi exec). |
