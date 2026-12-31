---
url: /pt-br/mod/scoop.md
---
# x scoop

Módulo aprimorado baseado no scoop, com download automático, busca eficiente, aceleração por espelho e conclusão de comandos para integração contínua com o shell

## Exemplo

Listar os softwares instalados

```sh
x scoop ls/list
```

Ativar o aria2 para baixar pacotes usando várias threads

```sh
x scoop aria2 enable
```

Ver informações detalhadas sobre o Telegram

```sh
x scoop info telegram --verbose
```

Não usar o cache local e baixar novamente a versão mais recente do Telegram a partir da fonte remota

```sh
x scoop install telegram --no-cache
```

Exibir os buckets atualmente disponíveis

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

Baixar de um bucket de terceiros

```sh
x scoop install <bucket name>/<app_name>
```

Usando comandos nativos de proxy

```sh
x scoop config proxy 127.0.0.0:8888
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x scoop qs](/pt-br/mod/scoop/qs.md) | Use o scoop-search para localizar rapidamente os aplicativos disponíveis. |
| [x scoop aria2](/pt-br/mod/scoop/aria2.md) | Ativar/desativar aria2 |
| [x scoop config](/pt-br/mod/scoop/config.md) | Obter ou definir valores de configuração |
| [x scoop proxy](/pt-br/mod/scoop/proxy.md) | Usar um proxy com o módulo proxy do x-cmd |
| [x scoop mirror](/pt-br/mod/scoop/mirror.md) | Exibir ou alterar o espelho atual usado pelo Scoop |
| [x scoop ls](/pt-br/mod/scoop/ls.md) | Listar os aplicativos instalados |
| [x scoop la](/pt-br/mod/scoop/la.md) | Listar todo o software que pode ser instalado |
| [x scoop ddgo](/pt-br/mod/scoop/ddgo.md) | Use o DuckDuckGo para pesquisar informações relevantes no github.com/ScoopInstaller |
| [x scoop ddgoai](/pt-br/mod/scoop/ddgoai.md) | Usar o DuckDuckGo e o módulo de IA para resumir e filtrar informações relevantes do github.com/ScoopInstaller |
| [x scoop --](/pt-br/mod/scoop/--.md) | Executar o comando nativo do scoop |
