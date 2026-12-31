---
url: /pt-br/mod/winget.md
---
# x winget

Invocar o instalador winget pela linha de comando em terminais WSL2 ou Git Bash para instalar, atualizar e gerenciar rapidamente pacotes do Windows

## Exemplo

Listar todo o software instalado

```sh
x winget ls
```

Instalar o 7zip usando o winget

```sh
x winget install 7zip
```

Definir a fonte de imagem como o espelho interno da China

```sh
x winget mirror set ustc
```

Definir os parâmetros do servidor proxy como 127.0.0.1:8080

```sh
x winget proxy use 127.0.0.1:8080
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x winget mirror](/pt-br/mod/winget/mirror.md) | Gerenciar a fonte de espelho do winget |
| [x winget install](/pt-br/mod/winget/install.md) | Instalar o aplicativo especificado |
| [x winget proxy](/pt-br/mod/winget/proxy.md) | Exibir ou alterar o proxy atual usado pelo winget |
| [x winget ls](/pt-br/mod/winget/ls.md) | Listar o software instalado |
| [x winget la](/pt-br/mod/winget/la.md) | Listar o software instalável |
| [x winget ddgo](/pt-br/mod/winget/ddgo.md) | Usar o DuckDuckGo para pesquisar informações relevantes em learn.microsoft.com e github.com/microsoft/winget-pkgs |
| [x winget ddgoai](/pt-br/mod/winget/ddgoai.md) | Usar o DuckDuckGo e o módulo de IA para resumir e filtrar informações relevantes de learn.microsoft.com e github.com/microsoft/winget-pkgs |
| [x winget --](/pt-br/mod/winget/--.md) | Executar o comando nativo do winget |
