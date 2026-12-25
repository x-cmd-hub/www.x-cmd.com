---
url: /pt-pt/mod/gcal.md
---
# x gcal

Este módulo de melhoria fornece um wrapper em torno do GNU gcal para simplificar a configuração e a personalização do comportamento, alargando ainda mais a sua funcionalidade.

## Exemplos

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gcal -hh](/pt-pt/mod/gcal/-hh.md) | Apresentar o texto de ajuda alargado e sair do programa |
| [x gcal -L](/pt-pt/mod/gcal/-L.md) | Apresentar a licença do software e sair do programa |
| [x gcal -V](/pt-pt/mod/gcal/-V.md) | Apresentar as informações de versão e sair do programa |
| [x gcal -p](/pt-pt/mod/gcal/-p.md) | Direcionar a saída através do paginador externo `less` |
| [x gcal init](/pt-pt/mod/gcal/init.md) | Inicializar a configuração no modo interativo |
| [x gcal cfg](/pt-pt/mod/gcal/cfg.md) | Gerir ficheiros de configuração e preferências, como o código do país e o tipo de calendário |
| [x gcal cur](/pt-pt/mod/gcal/cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x gcal cc](/pt-pt/mod/gcal/cc.md) | Mostrar os códigos de país suportados para a configuração de feriados |
| [x gcal --runmain](/pt-pt/mod/gcal/--runmain.md) | Executar diretamente o comando gcal (o gcal instalado no sistema será usado primeiro; caso contrário, será usado o gcal fornecido pelo pixi exec). |
