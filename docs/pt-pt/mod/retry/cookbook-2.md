---
url: /pt-pt/mod/retry/cookbook-2.md
---

# x retry – Alvos de repetição compatíveis

Como um comando de repetição binário só consegue repetir comandos externos e não consegue repetir funções shell definidas no shell atual, o objetivo de design do módulo `x retry` é oferecer suporte para funções shell.

No entanto, com o uso mais aprofundado, ainda existem alguns casos que exigem tratamento especial. Vamos cobrir:

## Repetir comandos definidos via Alias

Como um alias funciona como uma macro e precisa de ser expandido no momento da definição, executá-lo depende da função `eval`.

Por exemplo, definimos um alias:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

Se tu usares `x retry watch-some-file` diretamente, vai encontrar `command not found`.

Nesse caso, tu podes usar `x retry eval 'watch-some-file'`

Em geral, **o comportamento de alias em alguns shells POSIX pode ser um pouco complexo, por isso recomendamos usar funções sempre que possível**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## Como passar variáveis de ambiente

Por exemplo, quando o comando a ser executado precisa de variáveis de ambiente

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**Método 1**: prefixe as variáveis de ambiente antes do `retry`

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

**Método 2**: usando `eval`

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

Na verdade, estamos a considerar implementar o Método 3:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

Atualmente, o Método 3 não está implementado porque não identificamos um caso de uso necessário. Se tu encontrares um cenário que não se encaixa no Método 1 ou no Método 2, por favor [nos avise](https://x-cmd.com/start/community).

## Repetir funções definidas no nushell (ou fish, pwsh, elvish etc.) dentro do mesmo Shell

Isso não é compatível no momento porque, em ambientes shell não-POSIX, o x-cmd executa como comando externo, e funções definidas no nushell não podem ser passadas.

No entanto, assim como o `x cd`, planeamos oferecer uma implementação dedicada no futuro para ativar essa funcionalidade.
