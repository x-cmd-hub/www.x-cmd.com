---
url: /pt-pt/mod/cosmo.md
---
# x cosmo

A suite de aplicações cosmo refere-se a ferramentas de software compiladas com a biblioteca C do Cosmopolitan. O Cosmopolitan é um projeto de código aberto desenvolvido por Justine Tunney, que tem como objetivo compilar programas em C/C++ em binários universais capazes de correr em vários sistemas operativos, como Windows, Linux e macOS, sem necessidade de máquinas virtuais ou interpretadores.

Para mais informações sobre o projeto Cosmopolitan, acede a https://justine.lol/cosmopolitan/


::: tip
"x cosmo &lt;bin&gt;" utiliza por defeito o carregador APE (descarregado automaticamente na primeira utilização) para executar o binário, o que equivale a "x cosmo --aperun &lt;bin&gt;".
:::


## Exemplos

Seleção interativa do programa a ser usado

```sh
x cosmo
```

Usa o lua do cosmo

```sh
x cosmo lua
```

Instalar lua no diretório especificado

```sh
x cosmo -i lua <target directory>
```

Usa a TUI para selecionar um diretório da lista de diretórios na variável PATH atual e instalar `make` nesse diretório

```sh
x cosmo -i make
```
## Introdução



O módulo cosmo foi feito para ajudar a instalar e usar rapidamente ficheiros binários compilados com a [Cosmopolitan Libc](https://github.com/jart/cosmopolitan).



:::info

A Cosmopolitan Libc transforma o C numa linguagem compila-uma-vez-executa-em-qualquer-lugar, como o Java, só que sem precisar de interpretador ou máquina virtual.

Em vez disso, ela reconfigura o GCC e o Clang padrão para gerar um formato poliglota aprovado pela POSIX, que executa nativamente em Linux + Mac + Windows + FreeBSD OpenBSD + NetBSD + BIOS com a melhor desempenho possível e o menor tamanho imaginável.

Foi criada pela lendária programadora [Justin Tunney](https://justine.lol/). Olhe as obras dela e se renda!

:::



Este módulo usa por defeito o cosmo APE loader para executar os ficheiros binários:


- Evita os problemas de inicialização que aparecem ao executar binários cosmo direto em ambientes como WINE e WSL
- Esse método leva menos tempo para iniciar



Além disso, o módulo também oferece:


- Interface interativa: digita `x cosmo` para listar todos os binários cosmo numa lista interativa, o que facilita a pesquisa e reduz erros de digitação.
- Instalação global: tu podes usar o comando `x cosmo -i` para instalar o binário no diretório `/usr/bin`, sem precisar indicar um loader na execução.
- Integração com módulos: alguns módulos do x-cmd já trazem binários cosmo integrados. Por exemplo, tu podes usar `x make` e `x qjs` para usar os binários cosmo do make e do qjs.

## Utilização

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da aplicação |
| `#2` | argumento do programa |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cosmo use](/pt-pt/mod/cosmo/use.md) | Instalar a ferramenta no ambiente global do utilizador atual |
| [x cosmo unuse](/pt-pt/mod/cosmo/unuse.md) | Cancelar o uso do programa especificado no ambiente global |
| [x cosmo --install](/pt-pt/mod/cosmo/--install.md) | Instalar a aplicação no diretório especificado |
| [x cosmo --ape](/pt-pt/mod/cosmo/--ape.md) | Usar e registar o carregador APE |
| [x cosmo --run](/pt-pt/mod/cosmo/--run.md) | Executar a aplicação especificada da série cosmo |
| [x cosmo --add](/pt-pt/mod/cosmo/--add.md) | Instalar e implementar a aplicação especificada |
| [x cosmo --ll](/pt-pt/mod/cosmo/--ll.md) | Listar todas as aplicações disponíveis |
| [x cosmo --ls](/pt-pt/mod/cosmo/--ls.md) | Listar aplicações no modo interativo |
| [x cosmo --which](/pt-pt/mod/cosmo/--which.md) | Obter o caminho de instalação da aplicação especificada |
| [x cosmo --author](/pt-pt/mod/cosmo/--author.md) | Ver mais informações sobre os autores do Cosmopolitan |
