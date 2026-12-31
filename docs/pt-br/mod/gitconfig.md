---
url: /pt-br/mod/gitconfig.md
---
# x gitconfig

Gerenciamento da configuração do Git
## Introdução



Gerencie a configuração Git do projeto usando arquivos YAML declarativos, com uma solução pronta para usar que cuida do arquivo `.git/config` do projeto.



## Uso


1. Crie um arquivo de configuração declarativo chamado `.x-cmd/git/config.yml` no diretório raiz do projeto.
2. Escreva as configurações do Git. Oferecemos dois métodos de escrita, e aqui estão exemplos de código:
```yml
# 1. Use `.` para relações hierárquicas.
core.editor: vim
# 2. Use objetos aninhados.
core:
  editor: vim
```
3. Rode o comando para aplicar as mudanças: `x gitconfig apply`



## Combine com o Módulo de Tema para Avisos de Mudança



O módulo [theme](/pt-br/mod/theme.md) compara as horas de modificação dos arquivos de configuração no diretório do projeto. Ele insere avisos de mudança no prompt do comando, lembrando o usuário de aplicar as configurações quando necessário.


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## Configure Depois de Clonar o Repositório



Ao usar `x git clone`, `x gh cl`, `x gt cl` e outros comandos de CLI da série git do x-cmd para clonar um projeto, eles disparam um `apply` para aplicar as configurações.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gitconfig apply](/pt-br/mod/gitconfig/apply.md) | aplicar um yml de configuração do git |
