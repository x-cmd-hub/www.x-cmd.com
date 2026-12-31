---
url: /pt-br/mod/githook.md
---
# x githook

Gerenciamento de Git Hooks
## Introdução



Use arquivos YAML de configuração declarativos para gerenciar os Git Hooks do seu projeto.



Git Hooks: são scripts personalizados que podem ser definidos para rodar durante operações do Git, como verificar o estilo do código, fazer lint de dados e mais, antes do commit.



Ao desenvolver o módulo [gitconfig](/pt-br/mod/gitconfig.md), percebemos que a forma de gerenciar os Git Hooks varia entre os diferentes ecossistemas de linguagem. Por exemplo, o Node.js tem o Husky, o Python tem o pre-commit, e essas ferramentas costumam depender de runtimes de linguagem e ter métodos de configuração e uso diferentes.



Nesse contexto, separamos o gerenciamento de Git Hooks do módulo gitconfig e criamos o módulo githook. Este módulo tem como objetivo oferecer um jeito mais universal e prático de gerenciar Git Hooks, entregue uma ferramenta de gerenciamento de Git Hooks pronta para usar, sem precisar baixar pacotes extras.



## Uso


1. Crie um arquivo de configuração declarativo chamado `.x-cmd/git/hook.yml` no diretório raiz do projeto.
2. Escreva os comandos dos Git Hooks no arquivo de configuração. Por exemplo:
```yml
pre-commit: echo "pre-commit"
post-commit: |
  echo "post-commit-1"
  echo "post-commit-2"
```
3. Rode o comando para aplicar as mudanças: `x githook apply`



## `apply` Automático



Depois de rodar o comando `x githook apply` ou `x gitconfig apply` pela primeira vez no seu projeto, se você fizer mudanças na configuração dos hooks, elas serão aplicadas automaticamente com base nas horas de modificação dos arquivos, antes de disparar o hook.



:::info

Por motivos de eficiência, o x-cmd não é carregado no ambiente de execução do hook.



Se quiser usar o `x` no ambiente do hook, você pode carregá-lo assim:
```yml
pre-commit: |
  . "$HOME/.x-cmd.root/X"
  x cowsay "pre-commit"
```

:::



## Configure Depois de Clonar o Repositório



Ao usar `x git clone`, `x gh cl`, `x gt cl` e outros comandos de CLI da série git do x-cmd para clonar um projeto, eles disparam um `apply` para aplicar as configurações.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x githook apply](/pt-br/mod/githook/apply.md) | Aplicar um arquivo de configuração yml |
| [x githook clear](/pt-br/mod/githook/clear.md) | Apagar os arquivos de hooks e cancelar a configuração |
