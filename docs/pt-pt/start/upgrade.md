---
url: /pt-pt/start/upgrade.md
---

# Atualizar para a versão mais recente

## Início rápido

```bash
x upgrade
```

Ou executa novamente o script de instalação:

```bash
eval "$(curl https://get.x-cmd.com)"
```

## Explicação

Só publicamos versões que passaram por testes internos rigorosos. O `latest` sempre aponta para a versão estável mais recente, e o script de instalação descarrega e atualiza automaticamente.

**Métodos de atualização:**

::::ol
:::li Usar o script de instalação
`eval "$(curl https://get.x-cmd.com)"` — este script serve tanto para a primeira instalação quanto para atualizações.
:::
:::li Usar o comando `x upgrade`
Este comando verifica primeiro se existe uma nova versão e, se houver, executa o método 1.
:::
::::

## A atualização não afeta shells abertos

Para garantir a estabilidade dos shells abertos e a fiabilidade na execução de scripts POSIX Shell, o processo de atualização não apaga o código existente do x-cmd. Ambientes de shell que já carregaram versões antigas não são afetados pelas versões novas.

::::ol
:::li Exemplo de cenário
1. Tens um Shell aberto (Shell-A) que carregou a versão apontada pelo `latest` (por exemplo, v0.1.15)
2. Executas uma atualização, e o `latest` passa a apontar para v0.2.0
3. Depois da atualização:
   - O Shell-A continua a usar o x-cmd v0.1.15
   - Os novos shells abertos vão usar o x-cmd v0.2.0
:::
:::li Como o Shell que executou o comando de atualização é tratado?
1. Se o Shell que executou o comando de atualização ainda não carregou o x-cmd, ele carregará a versão mais recente depois da atualização
2. Se o Shell que executou o comando de atualização já carregou o x-cmd, ele não carregará imediatamente a versão mais recente depois da atualização. O sistema inicia um novo Shell dentro daquele Shell e carrega a versão mais recente do x-cmd
:::
::::

## [Modo de runtime do x-cmd](/pt-pt/start/shell.md)

### O x-cmd como biblioteca POSIX Shell

Para o POSIX Shell, o x-cmd é uma biblioteca e não um script ou comando externo. Por isso, o hot-plug é muito difícil.

O hot-plug já foi tentado, mas, por causa das modificações frequentes em variáveis de ambiente (os utilizadores também modificam variáveis de ambiente ao usar o shell) e da necessidade de manter a operação eficiente do x-cmd e a simplicidade e a manutenibilidade do código, esse desenho acabou por ser abandonado. Por isso, a escolha evita carregar versões diferentes do x-cmd num mesmo shell, **garantindo que ele seja carregado apenas uma vez**.

### Para Nushell, Elvish, Tcsh, Xonsh e Powershell

Para esses shells, o x-cmd parece-se mais com um comando externo; atualmente, não há bloqueio da versão do x-cmd em shells não-POSIX abertos.

No futuro, há planos de bloquear a versão do x-cmd em ambientes de shell não-POSIX para melhorar a estabilidade do ambiente.
