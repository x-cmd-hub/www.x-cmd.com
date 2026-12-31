---
url: /pt-br/mod/uninstall/cookbook-1.md
---

# x uninstall - Seu assistente multiplataforma de desinstalação de software

No trabalho diário de linha de comando, é comum usarmos gerenciadores de pacotes diferentes (como `brew`, `apt`, `scoop` etc.) para instalar várias ferramentas e programas. Com o tempo, gerenciar essas instalações espalhadas — especialmente desinstalá-las — fica trabalhoso. Você precisa lembrar qual gerenciador foi usado para instalar cada pacote e procurar o comando de desinstalação correspondente.

O comando `x uninstall` foi criado para resolver esse ponto painful. Ele oferece uma interface e um fluxo de trabalho unificados para ajudar você a encontrar e desinstalar rapidamente softwares instalados por vários métodos, ou até desinstalar o próprio `x-cmd`.

## Desinstalação interativa: gerenciamento de software em um só lugar

Quando você esquece qual gerenciador de pacotes instalou um determinado software, ou quer ver quais softwares estão instalados no seu sistema e podem ser gerenciados pelo `x-cmd`, basta rodar `x uninstall`.

```sh
x uninstall
```

Depois de executar esse comando, o `x uninstall` abre uma interface de aplicativo interativa. Ele tenta listar os softwares instalados por diferentes gerenciadores de pacotes (como Homebrew, APT, Scoop etc., dependendo do seu sistema e das instalações). Você pode navegar nessa lista com facilidade, selecionar o software que quer tratar e depois escolher desinstalá-lo ou ver informações de instalação mais detalhadas.

![1](/pt-br/image/mod/uninstall.1_1.webp)

Essa abordagem interativa simplifica bastante o gerenciamento de software, permitindo que você conclua operações de desinstalação sem precisar decorar comandos complicados — basta apontar e clicar.

## Desinstalação precisa: especifique o gerenciador e o software

Se você sabe claramente qual software quer desinstalar e qual gerenciador de pacotes foi usado para instalá-lo, use o subcomando `rm` para uma desinstalação rápida e precisa.

Por exemplo, para desinstalar o pacote `bat` instalado via `brew`:

```sh
x uninstall rm brew bat
```

Esse comando invoca diretamente a função de desinstalação do `brew` para remover o `bat`. O formato básico é:

```
x uninstall rm <package-manager-name> <package-name>
```

::: tip
Esse método é ideal para uso em scripts ou quando você já tem um alvo claro e quer concluir a tarefa em um passo, sem entrar na interface interativa
:::

## Desinstalando o x-cmd: auto-remoção segura

Se você decidir parar de usar o `x-cmd`, o `x uninstall` também oferece uma opção para desinstalar a si mesmo.

```sh
x uninstall self
```

Executar esse comando te guia pelo processo de desinstalação do `x-cmd`. Como se trata de uma operação significativa (ela remove os arquivos centrais do `x-cmd` e as configurações relacionadas), o `x uninstall self` normalmente oferece prompts claros e etapas de confirmação para garantir que você entenda as consequências e evitar operações acidentais.

![2](/pt-br/image/mod/uninstall.1_2.webp)

::: warning
Desinstalar o x-cmd é irreversível. Prossiga com cuidado.
:::

---

Resumindo, o `x uninstall` oferece um ponto de entrada unificado poderoso e conveniente para gerenciar e desinstalar softwares de linha de comando de diferentes origens por meio da sua interface interativa. Seja para manutenção diária ou operações precisas, ele ajuda você a resolver a tarefa com facilidade.
