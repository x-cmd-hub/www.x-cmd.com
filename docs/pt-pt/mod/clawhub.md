---
url: /pt-pt/mod/clawhub.md
---
# x clawhub

O ClawHub é o mercado de skills disponibilizado pela equipa OpenClaw, que oferece uma coleção selecionada de pacotes de skills de qualidade.

O módulo clawhub é o wrapper CLI leve do x-cmd para a API da plataforma ClawHub, permitindo pesquisar, visualizar, descarregar, publicar e gerir pacotes de skills.


::: tip Os utilizadores na China são acelerados por defeito através de um site espelho (cn.clawhub-mirror.com) mantido pelo Huoshang Engine.
O espelho pode apresentar atrasos de sincronização — skills publicadas recentemente podem estar temporariamente indisponíveis.

Para voltar ao site principal, executa `x clawhub --cfg endpoint="https://clawhub.ai"`.
:::

::: tip
Executa primeiro `x clawhub login` para usar funcionalidades que exigem autenticação, como publicar
:::

::: tip
API do ClawHub - https://clawhub.ai/api/v1/openapi.json
:::


## Exemplos

Explorar as skills mais recentes

```sh
x clawhub explore
```

Ver as 10 skills em alta

```sh
x clawhub explore --sort trending --limit 10
```

Pesquisar skills que contenham http

```sh
x clawhub search "http"
```

Ver os detalhes da skill

```sh
x clawhub skill get ontology
```

Descarregar o pacote de skills para um ficheiro

```sh
x clawhub download ontology -o ./ontology.zip
```

Iniciar sessão com token

```sh
x clawhub login clh_xxxx
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x clawhub --cfg](/pt-pt/mod/clawhub/--cfg.md) | Gerir itens de configuração (ver/definir/eliminar) |
| [x clawhub --cur](/pt-pt/mod/clawhub/--cur.md) | Apresentar os valores de configuração atualmente em vigor |
| [x clawhub login](/pt-pt/mod/clawhub/login.md) | Iniciar sessão na conta ClawHub |
| [x clawhub logout](/pt-pt/mod/clawhub/logout.md) | Terminar sessão da conta ClawHub |
| [x clawhub whoami](/pt-pt/mod/clawhub/whoami.md) | Apresentar as informações da conta com sessão iniciada |
| [x clawhub account](/pt-pt/mod/clawhub/account.md) | Gestão de contas (whoami/login/logout) |
| [x clawhub explore](/pt-pt/mod/clawhub/explore.md) | Explorar as skills mais recentes |
| [x clawhub search](/pt-pt/mod/clawhub/search.md) | Pesquisar no mercado de skills do ClawHub |
| [x clawhub skill](/pt-pt/mod/clawhub/skill.md) | Gestão de skills (pesquisar/obter/publicar/eliminar/transferir) |
| [x clawhub download](/pt-pt/mod/clawhub/download.md) | Descarregar um pacote de skills |
| [x clawhub check](/pt-pt/mod/clawhub/check.md) | Verificar o diretório local de skills à procura de problemas antes da publicação |
| [x clawhub preview](/pt-pt/mod/clawhub/preview.md) | Criar uma pré-visualização de publicação da skill em /tmp |
| [x clawhub publish](/pt-pt/mod/clawhub/publish.md) | Fluxo completo de publicação (check -&gt; preview -&gt; upload) |
