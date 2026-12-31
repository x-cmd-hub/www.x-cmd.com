---
url: /pt-br/mod/cosmo.md
---
# x cosmo

A suíte de aplicativos cosmo refere-se a ferramentas de software compiladas com a biblioteca C do Cosmopolitan. O Cosmopolitan é um projeto de código aberto desenvolvido por Justine Tunney, que tem como objetivo compilar programas em C/C++ em binários universais capazes de rodar em vários sistemas operacionais como Windows, Linux e macOS, sem a necessidade de máquinas virtuais ou interpretadores.

Para mais informações sobre o projeto Cosmopolitan, acesse https://justine.lol/cosmopolitan/


::: tip
"x cosmo &lt;bin&gt;" utiliza por padrão o carregador APE (baixado automaticamente na primeira utilização) para executar o binário, equivalente a "x cosmo --aperun &lt;bin&gt;".
:::


## Exemplo

Seleção interativa do programa a ser usado

```sh
x cosmo
```

Use o lua do cosmo

```sh
x cosmo lua
```

Instalar lua no diretório especificado

```sh
x cosmo -i lua <target directory>
```

Use TUI para selecionar um diretório da lista de diretórios na variável PATH atual e instalar `make` nesse diretório

```sh
x cosmo -i make
```
## Introdução



O módulo cosmo foi feito para ajudar a instalar e usar rapidamente arquivos binários compilados com a [Cosmopolitan Libc](https://github.com/jart/cosmopolitan).



:::info

A Cosmopolitan Libc transforma o C numa linguagem compila-uma-vez-roda-em-qualquer-lugar, como o Java, só que sem precisar de interpretador ou máquina virtual.

Em vez disso, ela reconfigura o GCC e o Clang padrão para gerar um formato poliglota aprovado pela POSIX, que roda nativamente em Linux + Mac + Windows + FreeBSD OpenBSD + NetBSD + BIOS com a melhor performance possível e o menor tamanho imaginável.

Foi criada pela lendária programadora [Justin Tunney](https://justine.lol/). Olhe as obras dela e se renda!

:::



Este módulo usa por padrão o cosmo APE loader para rodar os arquivos binários:


- Evita os problemas de inicialização que aparecem ao rodar binários cosmo direto em ambientes como WINE e WSL
- Esse método leva menos tempo para iniciar



Além disso, o módulo também oferece:


- Interface interativa: digite `x cosmo` para listar todos os binários cosmo em uma lista interativa, o que facilita a busca e reduz erros de digitação.
- Instalação global: você pode usar o comando `x cosmo -i` para instalar o binário no diretório `/usr/bin`, sem precisar indicar um loader na execução.
- Integração com módulos: alguns módulos do x-cmd já trazem binários cosmo integrados. Por exemplo, você pode usar `x make` e `x qjs` para usar os binários cosmo do make e do qjs.

## Uso

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do aplicativo |
| `#2` | argumento do programa |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cosmo use](/pt-br/mod/cosmo/use.md) | Instalar a ferramenta no ambiente global do usuário atual |
| [x cosmo unuse](/pt-br/mod/cosmo/unuse.md) | Cancelar o uso do programa especificado no ambiente global |
| [x cosmo --install](/pt-br/mod/cosmo/--install.md) | Instalar o aplicativo no diretório especificado |
| [x cosmo --ape](/pt-br/mod/cosmo/--ape.md) | Usar e registrar o carregador APE |
| [x cosmo --run](/pt-br/mod/cosmo/--run.md) | Executar o aplicativo especificado da série cosmo |
| [x cosmo --add](/pt-br/mod/cosmo/--add.md) | Instalar e implantar o aplicativo especificado |
| [x cosmo --ll](/pt-br/mod/cosmo/--ll.md) | Listar todos os aplicativos disponíveis |
| [x cosmo --ls](/pt-br/mod/cosmo/--ls.md) | Listar aplicativos no modo interativo |
| [x cosmo --which](/pt-br/mod/cosmo/--which.md) | Obter o caminho de instalação do aplicativo especificado |
| [x cosmo --author](/pt-br/mod/cosmo/--author.md) | Ver mais informações sobre os autores do Cosmopolitan |
