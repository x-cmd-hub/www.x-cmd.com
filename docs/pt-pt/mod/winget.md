---
url: /pt-pt/mod/winget.md
---
# x winget

Invocar o instalador winget através da linha de comandos em terminais WSL2 ou Git Bash para instalar, atualizar e gerir rapidamente pacotes do Windows

## Exemplos

Listar todo o software instalado

```sh
x winget ls
```

Instalar o 7zip com o winget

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x winget mirror](/pt-pt/mod/winget/mirror.md) | Gerir a fonte de espelho do winget |
| [x winget install](/pt-pt/mod/winget/install.md) | Instalar a aplicação especificada |
| [x winget proxy](/pt-pt/mod/winget/proxy.md) | Mostrar ou alterar o proxy atual usado pelo winget |
| [x winget ls](/pt-pt/mod/winget/ls.md) | Listar o software instalado |
| [x winget la](/pt-pt/mod/winget/la.md) | Listar o software instalável |
| [x winget ddgo](/pt-pt/mod/winget/ddgo.md) | Usar o DuckDuckGo para pesquisar informações relevantes em learn.microsoft.com e github.com/microsoft/winget-pkgs |
| [x winget ddgoai](/pt-pt/mod/winget/ddgoai.md) | Usar o DuckDuckGo e o módulo de IA para resumir e filtrar informações relevantes de learn.microsoft.com e github.com/microsoft/winget-pkgs |
| [x winget --](/pt-pt/mod/winget/--.md) | Executar o comando nativo do winget |
