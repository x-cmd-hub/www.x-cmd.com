---
url: /pt-pt/mod/uninstall/cookbook-1.md
---

# x uninstall - o teu assistente multiplataforma de desinstalação de software

No trabalho diário de linha de comandos, é comum usarmos gestores de pacotes diferentes (como `brew`, `apt`, `scoop` etc.) para instalar várias ferramentas e programas. Com o tempo, gerir essas instalações espalhadas — especialmente desinstalá-las — fica trabalhoso. Tu precisas lembrar qual gestor foi usado para instalar cada pacote e procurar o comando de desinstalação correspondente.

O comando `x uninstall` foi criado para resolver esse ponto painful. Ele oferece uma interface e um fluxo de trabalho unificados para ajudar-te a encontrar e desinstalar rapidamente software instalados por vários métodos, ou até desinstalar o próprio `x-cmd`.

## Desinstalação interativa: gestão de software num só lugar

Quando tu esqueces qual gestor de pacotes instalou um determinado software, ou queres ver quais software estão instalados no teu sistema e podem ser geridos pelo `x-cmd`, basta executar `x uninstall`.

```sh
x uninstall
```

Depois de executar esse comando, o `x uninstall` abre uma interface de aplicação interativa. Ele tenta listar os softwares instalados por diferentes gestores de pacotes (como Homebrew, APT, Scoop etc., dependendo do teu sistema e das instalações). Tu podes navegar nessa lista com facilidade, selecionar o software que quer tratar e depois escolher desinstalá-lo ou ver informações de instalação mais detalhadas.

![1](/pt-pt/image/mod/uninstall.1_1.webp)

Essa abordagem interativa simplifica bastante a gestão de software, permitindo que tu concluas operações de desinstalação sem precisar decorar comandos complicados — basta apontar e clicar.

## Desinstalação precisa: especifica o gestor e o software

Se tu sabes claramente qual software quer desinstalar e qual gestor de pacotes foi usado para instalá-lo, usa o subcomando `rm` para uma desinstalação rápida e precisa.

Por exemplo, para desinstalar o pacote `bat` instalado via `brew`:

```sh
x uninstall rm brew bat
```

Esse comando invoca diretamente a função de desinstalação do `brew` para remover o `bat`. O formato básico é:

```
x uninstall rm <package-manager-name> <package-name>
```

::: tip
Esse método é ideal para uso em scripts ou quando tu já tens um alvo claro e queres concluir a tarefa num passo, sem entrar na interface interativa
:::

## Desinstalar o x-cmd: auto-remoção segura

Se tu decidires parar de usar o `x-cmd`, o `x uninstall` também oferece uma opção para desinstalar a si mesmo.

```sh
x uninstall self
```

Executar esse comando te guia pelo processo de desinstalação do `x-cmd`. Como se trata de uma operação significativa (ela remove os ficheiros centrais do `x-cmd` e as configurações relacionadas), o `x uninstall self` normalmente oferece prompts claros e etapas de confirmação para garantir que tu entendas as consequências e evitar operações acidentais.

![2](/pt-pt/image/mod/uninstall.1_2.webp)

::: warning
Desinstalar o x-cmd é irreversível. Prossiga com cuidado.
:::

---

Resumindo, o `x uninstall` oferece um ponto de entrada unificado poderoso e conveniente para gerir e desinstalar software de linha de comandos de diferentes origens por meio da sua interface interativa. Seja para manutenção diária ou operações precisas, ele ajuda-te a resolver a tarefa com facilidade.
