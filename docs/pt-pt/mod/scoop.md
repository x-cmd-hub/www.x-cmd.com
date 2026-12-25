---
url: /pt-pt/mod/scoop.md
---
# x scoop

Módulo melhorado baseado no scoop, com descarregamento automático, pesquisa eficiente, aceleração por espelho e conclusão de comandos para integração contínua com o shell

## Exemplos

Listar o software instalado

```sh
x scoop ls/list
```

Ativar o aria2 para descarregar pacotes usando várias threads

```sh
x scoop aria2 enable
```

Ver informações detalhadas sobre o Telegram

```sh
x scoop info telegram --verbose
```

Não usar a cache local e descarregar novamente a versão mais recente do Telegram a partir da fonte remota

```sh
x scoop install telegram --no-cache
```

Apresentar os buckets atualmente disponíveis

```sh
x scoop bucket list
```

Adicionar um bucket conhecido

```sh
x scoop bucket add <bucket>
```

Adicionar um bucket de terceiros

```sh
x scoop bucket add <name> <repo>
```

Descarregar de um bucket de terceiros

```sh
x scoop install <bucket name>/<app_name>
```

Usar comandos nativos de proxy

```sh
x scoop config proxy 127.0.0.0:8888
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x scoop qs](/pt-pt/mod/scoop/qs.md) | Usa o scoop-search para localizar rapidamente as aplicações disponíveis. |
| [x scoop aria2](/pt-pt/mod/scoop/aria2.md) | Ativar/desativar aria2 |
| [x scoop config](/pt-pt/mod/scoop/config.md) | Obter ou definir valores de configuração |
| [x scoop proxy](/pt-pt/mod/scoop/proxy.md) | Usar um proxy com o módulo proxy do x-cmd |
| [x scoop mirror](/pt-pt/mod/scoop/mirror.md) | Apresentar ou alterar o espelho atual usado pelo Scoop |
| [x scoop ls](/pt-pt/mod/scoop/ls.md) | Listar as aplicações instaladas |
| [x scoop la](/pt-pt/mod/scoop/la.md) | Listar todo o software que pode ser instalado |
| [x scoop ddgo](/pt-pt/mod/scoop/ddgo.md) | Usa o DuckDuckGo para pesquisar informações relevantes no github.com/ScoopInstaller |
| [x scoop ddgoai](/pt-pt/mod/scoop/ddgoai.md) | Usar o DuckDuckGo e o módulo de IA para resumir e filtrar informações relevantes do github.com/ScoopInstaller |
| [x scoop --](/pt-pt/mod/scoop/--.md) | Executar o comando nativo do scoop |
