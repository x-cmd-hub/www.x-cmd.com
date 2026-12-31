---
url: /pt-br/mod/termux/proot-distro.md
---
# x termux proot-distro

Um gerenciador de distribuições Linux baseado em PRoot para o Termux, permitindo instalar e iniciar facilmente distribuições como Ubuntu e Debian.

## Exemplo

Listar as distribuições suportadas

```sh
x termux pd ls
```

Instalar a distribuição Ubuntu

```sh
x termux pd install ubuntu
```

Iniciar a distribuição Ubuntu

```sh
x termux pd run ubuntu
```

Entrar na distribuição Ubuntu

```sh
x termux pd login ubuntu
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | Vamos criar uma nova base de código para o proot-distro, que é uma versão modificada do termux-proot-distro original.

Usamos o aria2 em vez do curl para garantir downloads retomáveis (com um limite de concorrência de 2). Para usuários da China continental, alguns endereços do GitHub serão automaticamente convertidos em endereços do Codeberg.

Portanto, os usuários não precisam definir manualmente a fonte espelho através do comando mirror.

Como o proot-distro verifica o hashsum da imagem para garantir a segurança, o download será redirecionado de acordo.

Este comando ainda está em fase experimental. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | Instalar uma distribuição especificada. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | Executa um comando na distribuição especificada. Semelhante a `x termux pg login`, mas baixará e instalará automaticamente a distribuição.

Mais funcionalidades no estilo docker run serão adicionadas mais tarde.

Assim como no login, a criação de um contêiner proot leva algum tempo e, se o dispositivo Android tiver otimização de energia para o aplicativo Termux, isso pode causar variações no tempo de criação (no meu dispositivo varia de 2 s a 10 s, mas estabiliza em 2 s quando a otimização de energia está desativada). |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | Prepare o ambiente de execução do proot-distro, geralmente não é necessário chamá-lo manualmente.

A implementação é feita instalando o proot e o proot-distro via pkg, e o subcomando run o chamará automaticamente conforme necessário. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | Mostrar estas informações de ajuda. |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | Fazer backup de uma distribuição especificada. |
| [x termux proot-distro list](#x-termux-proot-distro-list) | Listar as distribuições suportadas e seu status de instalação. |
| [x termux proot-distro login](#x-termux-proot-distro-login) | Iniciar um shell de login para a distribuição especificada. |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | Excluir uma distribuição especificada. AVISO: este comando destrói dados! |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | Renomear uma distribuição instalada. |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | Reinstalar do zero uma distribuição especificada. AVISO: este comando destrói dados! |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | Restaurar uma distribuição especificada. AVISO: este comando destrói dados! |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | Limpar o cache dos arquivos baixados. |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | Copiar arquivos de/para a distribuição. |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | Imprime o diretório que armazena o diretório raiz da distribuição. |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | Entrar no diretório raiz da distribuição especificada. |


### x termux proot-distro cnpatch

Vamos criar uma nova base de código para o proot-distro, que é uma versão modificada do termux-proot-distro original.

Usamos o aria2 em vez do curl para garantir downloads retomáveis (com um limite de concorrência de 2). Para usuários da China continental, alguns endereços do GitHub serão automaticamente convertidos em endereços do Codeberg.

Portanto, os usuários não precisam definir manualmente a fonte espelho através do comando mirror.

Como o proot-distro verifica o hashsum da imagem para garantir a segurança, o download será redirecionado de acordo.

Este comando ainda está em fase experimental.


- **Uso**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

Instalar uma distribuição especificada.


- **Uso**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

Executa um comando na distribuição especificada. Semelhante a `x termux pg login`, mas baixará e instalará automaticamente a distribuição.

Mais funcionalidades no estilo docker run serão adicionadas mais tarde.

Assim como no login, a criação de um contêiner proot leva algum tempo e, se o dispositivo Android tiver otimização de energia para o aplicativo Termux, isso pode causar variações no tempo de criação (no meu dispositivo varia de 2 s a 10 s, mas estabiliza em 2 s quando a otimização de energia está desativada).


- **Exemplo**:

Executar ls /bin na distribuição Debian

```sh
x termux pd run debian ls /bin
```

Executar sh na distribuição Alpine

```sh
x termux pd run alpine sh
```

- **Uso**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

Prepare o ambiente de execução do proot-distro, geralmente não é necessário chamá-lo manualmente.

A implementação é feita instalando o proot e o proot-distro via pkg, e o subcomando run o chamará automaticamente conforme necessário.


- **Uso**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

Mostrar estas informações de ajuda.


- **Uso**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

Fazer backup de uma distribuição especificada.


- **Uso**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

Listar as distribuições suportadas e seu status de instalação.


- **Uso**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

Iniciar um shell de login para a distribuição especificada.


- **Uso**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

Excluir uma distribuição especificada. AVISO: este comando destrói dados!


- **Uso**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

Renomear uma distribuição instalada.


- **Uso**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

Reinstalar do zero uma distribuição especificada. AVISO: este comando destrói dados!


- **Uso**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

Restaurar uma distribuição especificada. AVISO: este comando destrói dados!


- **Uso**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

Limpar o cache dos arquivos baixados.


- **Uso**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

Copiar arquivos de/para a distribuição.


- **Uso**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

Imprime o diretório que armazena o diretório raiz da distribuição.


- **Uso**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

Entrar no diretório raiz da distribuição especificada.


- **Uso**:

```sh
x termux proot-distro|pd cd
```