---
url: /pt-pt/mod/zig.md
---
# x zig

Melhorias nos comandos do Zig


::: tip
Executa `x zig help` para obter ajuda sobre os comandos nativos do Zig
:::


## Exemplos

Inicializar compilação em C

```sh
x zig initcc
```

Listar pacotes Zig disponíveis

```sh
x zig pm la
```

Saída do ficheiro build.zig.zon em formato YAML

```sh
< build.zig.zon  x zig zon toyml
```

Reformatar o código Zig na forma canônica

```sh
x zig fmt path/to/file.zig
```

Compilar o projeto no diretório atual

```sh
x zig build
```
## Mirar a v0.12



Este módulo foi desenhado tendo a v0.12 em mente e deixará de suportar versões anteriores. A decisão é guiada por vários fatores:


- No nosso uso prático (principalmente para compilar e instalar bibliotecas de terceiros com Lua e LuaRocks), a versão v0.12 resolve algumas das falhas de compilação no macOS que existiam na v0.11.
- Vale notar que há diferenças de interface nos subcomandos entre zig v0.11 e v0.12. Como o zig ainda passa por iterações rápidas e os utilizadores atuais do zig provavelmente migram em breve para a v0.12, escolhemos decididamente a v0.12 como alvo de design.
- Observamos que muitos projetos em zig adotam diretamente a versão master do zig em vez das versões estáveis.
- O próprio Zig 0.12 introduz vários recursos novos, cujos detalhes podem ser encontrados em [zig pkg](/pt-pt/pkg/zig.md).



Vale notar que, embora o módulo seja desenhado tendo a v0.12 em mente, o x-cmd/pkg ainda oferece downloads e instalações para a v0.11, garantindo que os utilizadores possam continuar a usá-la sem problemas:


```sh
x env use zig=v0.11.0
zig run hi.zig          # O uso continua normal
```



## Objetivos e status atual



Este módulo ainda está em estágios iniciais de desenvolvimento e atualmente usa a biblioteca do x-cmd para melhorar o zig em três aspetos:


- Código Zig pode ser implantado e executado rapidamente:
  - Os utilizadores só precisam de executar `x hi.zig` para executar ficheiros Zig.
  - Para os utilizadores do hub, ficheiros Zig guardados no hub podem ser executados diretamente usando `x {username}:hi.zig`. Para mais sobre o hub, consulta [hub](https://hub.x-cmd.com).
- Simular um ambiente de compilador C com Zig: `x zig initcc`.
- Visualização melhorada dos comandos Zig:
  - `x zig zen`.
  - `x zig target`.



À medida que nossa compreensão de Zig se aprofunda, continuaremos aprimorando a funcionalidade do Zig, oferecendo uma experiência de desenvolvimento melhor para quem desenvolve com Zig.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | Encontrar pacotes Zig comuns |
| [x zig zon](#x-zig-zon) | Saída do ficheiro build.zig.zon em formato YAML |
| [x zig target](#x-zig-target) | Listar alvos de compilação disponíveis |
| [x zig initcc](#x-zig-initcc) | Inicializar compilação em C |
| [x zig zen](#x-zig-zen) | Imprimir o Zen of Zig e sair |
| [x zig help](#x-zig-help) | Imprimir ajuda para comandos nativos do Zig |
| [x zig build](#x-zig-build) | Compilar o projeto a partir de build.zig |
| [x zig fetch](#x-zig-fetch) | Copiar um pacote para o cache global e imprimir o seu hash |
| [x zig init](#x-zig-init) | Inicializar um pacote Zig no diretório atual |
| [x zig build-exe](#x-zig-build-exe) | Criar um executável a partir de ficheiros-fonte ou objeto |
| [x zig build-lib](#x-zig-build-lib) | Criar uma biblioteca a partir de ficheiros-fonte ou objeto |
| [x zig build-obj](#x-zig-build-obj) | Criar um objeto a partir de ficheiros-fonte ou objeto |
| [x zig test](#x-zig-test) | Criar e executar uma compilação de teste |
| [x zig run](#x-zig-run) | Criar um executável e executá-lo imediatamente |
| [x zig ast-check](#x-zig-ast-check) | Procurar erros simples de compilação em qualquer conjunto de ficheiros |
| [x zig fmt](#x-zig-fmt) | Reformatar o código-fonte Zig na forma canônica |
| [x zig reduce](#x-zig-reduce) | Minimizar um relatório de erro |
| [x zig translate-c](#x-zig-translate-c) | Converter código C em código Zig |
| [x zig ar](#x-zig-ar) | Usar o Zig como arquivador substituto |
| [x zig cc](#x-zig-cc) | Usar o Zig como compilador C substituto |
| [x zig c++](#x-zig-c) | Usar o Zig como compilador C++ substituto |
| [x zig dlltool](#x-zig-dlltool) | Usar o Zig como dlltool.exe substituto |
| [x zig lib](#x-zig-lib) | Usar o Zig como lib.exe substituto |
| [x zig ranlib](#x-zig-ranlib) | Usar o Zig como ranlib substituto |
| [x zig objcopy](#x-zig-objcopy) | Usar o Zig como objcopy substituto |
| [x zig rc](#x-zig-rc) | Usar o Zig como rc.exe substituto |
| [x zig env](#x-zig-env) | Imprimir caminho da lib, caminho de std, diretório de cache e versão |
| [x zig std](#x-zig-std) | Mostrar a documentação da biblioteca padrão num navegador |
| [x zig libc](#x-zig-libc) | Mostrar o ficheiro de caminhos da libc nativa ou validá-lo |
| [x zig version](#x-zig-version) | Imprimir o número da versão e sair |


### x zig pm

Encontrar pacotes Zig comuns


- **Exemplos**:

Listar pacotes Zig disponíveis

```sh
x zig pm la
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | Listar pacotes disponíveis |
| [x zig pm ls](#x-zig-pm-ls) | Mostrar informações do ficheiro local build.zig.zon |
| [x zig pm info](#x-zig-pm-info) | Mostrar informações do pacote especificado |
| [x zig pm lsv](#x-zig-pm-lsv) | Listar as informações de versão do pacote especificado |


### x zig pm la

Listar pacotes disponíveis


- **Utilização**:

```sh
x zig pm la [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-j`, `--json` | Saída em formato JSON |
| `-c`, `--csv` | Saída em formato CSV |
| `--app` | Mostra interativamente uma lista de todos os pacotes disponíveis |


### x zig pm ls

Mostrar informações do ficheiro local build.zig.zon


- **Utilização**:

```sh
x zig pm ls
```

### x zig pm info

Mostrar informações do pacote especificado


- **Utilização**:

```sh
x zig pm info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do pacote |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-j`, `--json` | Saída em formato JSON |
| `-y`, `--yml` | Saída em formato YAML |


### x zig pm lsv

Listar as informações de versão do pacote especificado


- **Utilização**:

```sh
x zig pm lsv
```

### x zig zon

Saída do ficheiro build.zig.zon em formato YAML


- **Exemplos**:

Saída do ficheiro build.zig.zon em formato YAML

```sh
< build.zig.zon  x zig zon toyml
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | Converter para o formato JSON |
| [x zig zon toyml](#x-zig-zon-toyml) | Converter para o formato YAML |


### x zig zon tojson

Converter para o formato JSON


- **Utilização**:

```sh
x zig zon tojson
```

### x zig zon toyml

Converter para o formato YAML


- **Utilização**:

```sh
x zig zon toyml
```

### x zig target

Listar alvos de compilação disponíveis


- **Utilização**:

```sh
x zig target|targets [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--nv` | Mostrar com interface de utilizador interativa |
| `--json` | Saída em formato JSON |
| `--yml` | Saída em formato YML |


### x zig initcc

Inicializar compilação em C


- **Utilização**:

```sh
x zig initcc
```

### x zig zen

Imprimir o Zen of Zig e sair


- **Utilização**:

```sh
x zig zen
```

### x zig help

Imprimir ajuda para comandos nativos do Zig


- **Utilização**:

```sh
x zig help
```

### x zig build

Compilar o projeto a partir de build.zig


- **Utilização**:

```sh
x zig build
```

### x zig fetch

Copiar um pacote para o cache global e imprimir o seu hash


- **Utilização**:

```sh
x zig fetch|f
```

### x zig init

Inicializar um pacote Zig no diretório atual


- **Utilização**:

```sh
x zig init
```

### x zig build-exe

Criar um executável a partir de ficheiros-fonte ou objeto


- **Utilização**:

```sh
x zig build-exe
```

### x zig build-lib

Criar uma biblioteca a partir de ficheiros-fonte ou objeto


- **Utilização**:

```sh
x zig build-lib
```

### x zig build-obj

Criar um objeto a partir de ficheiros-fonte ou objeto


- **Utilização**:

```sh
x zig build-obj
```

### x zig test

Criar e executar uma compilação de teste


- **Utilização**:

```sh
x zig test
```

### x zig run

Criar um executável e executá-lo imediatamente


- **Utilização**:

```sh
x zig run
```

### x zig ast-check

Procurar erros simples de compilação em qualquer conjunto de ficheiros


- **Utilização**:

```sh
x zig ast-check
```

### x zig fmt

Reformatar o código-fonte Zig na forma canônica


- **Utilização**:

```sh
x zig fmt
```

### x zig reduce

Minimizar um relatório de erro


- **Utilização**:

```sh
x zig reduce
```

### x zig translate-c

Converter código C em código Zig


- **Utilização**:

```sh
x zig translate-c
```

### x zig ar

Usar o Zig como arquivador substituto


- **Utilização**:

```sh
x zig ar
```

### x zig cc

Usar o Zig como compilador C substituto


- **Utilização**:

```sh
x zig cc
```

### x zig c++

Usar o Zig como compilador C++ substituto


- **Utilização**:

```sh
x zig c++
```

### x zig dlltool

Usar o Zig como dlltool.exe substituto


- **Utilização**:

```sh
x zig dlltool
```

### x zig lib

Usar o Zig como lib.exe substituto


- **Utilização**:

```sh
x zig lib
```

### x zig ranlib

Usar o Zig como ranlib substituto


- **Utilização**:

```sh
x zig ranlib
```

### x zig objcopy

Usar o Zig como objcopy substituto


- **Utilização**:

```sh
x zig objcopy
```

### x zig rc

Usar o Zig como rc.exe substituto


- **Utilização**:

```sh
x zig rc
```

### x zig env

Imprimir caminho da lib, caminho de std, diretório de cache e versão


- **Utilização**:

```sh
x zig env
```

### x zig std

Mostrar a documentação da biblioteca padrão num navegador


- **Utilização**:

```sh
x zig std
```

### x zig libc

Mostrar o ficheiro de caminhos da libc nativa ou validá-lo


- **Utilização**:

```sh
x zig libc
```

### x zig version

Imprimir o número da versão e sair


- **Utilização**:

```sh
x zig version
```