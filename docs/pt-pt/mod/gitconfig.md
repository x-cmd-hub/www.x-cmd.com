---
url: /pt-pt/mod/gitconfig.md
---
# x gitconfig

Gerenciamento da configuração do Git
## Introdução



Gere a configuração Git do projeto usando ficheiros YAML declarativos, com uma solução pronta para usar que cuida do ficheiro `.git/config` do projeto.



## Uso


1. Cria um ficheiro de configuração declarativo chamado `.x-cmd/git/config.yml` no diretório raiz do projeto.
2. Escreve as configurações do Git. Oferecemos dois métodos de escrita, e aqui estão exemplos de código:
```yml
# 1. Usa `.` para relações hierárquicas.
core.editor: vim
# 2. Usa objetos aninhados.
core:
  editor: vim
```
3. Executa o comando para aplicar as mudanças: `x gitconfig apply`



## Combina com o Módulo de Tema para Avisos de Mudança



O módulo [theme](/pt-pt/mod/theme.md) compara as horas de modificação dos ficheiros de configuração no diretório do projeto. Ele insere avisos de mudança no prompt do comando, lembrando o utilizador de aplicar as configurações quando necessário.


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## Configura Depois de Clonar o Repositório



Ao usar `x git clone`, `x gh cl`, `x gt cl` e outros comandos de CLI da série git do x-cmd para clonar um projeto, eles disparam um `apply` para aplicar as configurações.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gitconfig apply](/pt-pt/mod/gitconfig/apply.md) | aplicar um yml de configuração do git |
