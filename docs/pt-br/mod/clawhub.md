---
url: /pt-br/mod/clawhub.md
---
# x clawhub

O ClawHub é o mercado de skills fornecido pela equipe OpenClaw, oferecendo uma coleção curada de pacotes de skills de qualidade.

O módulo clawhub é o wrapper CLI leve do x-cmd para a API da plataforma ClawHub, permitindo pesquisar, visualizar, baixar, publicar e gerenciar pacotes de skills.


::: tip Usuários na China são acelerados por padrão por meio de um site espelho (cn.clawhub-mirror.com) mantido pelo Huoshang Engine.
O espelho pode apresentar atrasos de sincronização — skills recém-publicadas podem estar temporariamente indisponíveis.

Para voltar ao site principal, execute `x clawhub --cfg endpoint="https://clawhub.ai"`.
:::

::: tip
Execute `x clawhub login` primeiro para usar funcionalidades que exigem autenticação, como publicar
:::

::: tip
API do ClawHub - https://clawhub.ai/api/v1/openapi.json
:::


## Exemplo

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

Baixar o pacote de skills para um arquivo

```sh
x clawhub download ontology -o ./ontology.zip
```

Entrar com token

```sh
x clawhub login clh_xxxx
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x clawhub --cfg](/pt-br/mod/clawhub/--cfg.md) | Gerenciar itens de configuração (ver/definir/excluir) |
| [x clawhub --cur](/pt-br/mod/clawhub/--cur.md) | Exibir os valores de configuração atualmente em vigor |
| [x clawhub login](/pt-br/mod/clawhub/login.md) | Entrar na conta ClawHub |
| [x clawhub logout](/pt-br/mod/clawhub/logout.md) | Sair da conta ClawHub |
| [x clawhub whoami](/pt-br/mod/clawhub/whoami.md) | Exibir as informações da conta atualmente conectada |
| [x clawhub account](/pt-br/mod/clawhub/account.md) | Gerenciamento de contas (whoami/login/logout) |
| [x clawhub explore](/pt-br/mod/clawhub/explore.md) | Explorar as habilidades mais recentes |
| [x clawhub search](/pt-br/mod/clawhub/search.md) | Pesquisar no mercado de habilidades do ClawHub |
| [x clawhub skill](/pt-br/mod/clawhub/skill.md) | Gerenciamento de habilidades (pesquisar/obter/publicar/excluir/transferir) |
| [x clawhub download](/pt-br/mod/clawhub/download.md) | Baixar um pacote de habilidades |
| [x clawhub check](/pt-br/mod/clawhub/check.md) | Verificar o diretório local de habilidades em busca de problemas antes da publicação |
| [x clawhub preview](/pt-br/mod/clawhub/preview.md) | Criar uma pré-visualização de publicação da habilidade em /tmp |
| [x clawhub publish](/pt-br/mod/clawhub/publish.md) | Fluxo completo de publicação (check -&gt; preview -&gt; upload) |
