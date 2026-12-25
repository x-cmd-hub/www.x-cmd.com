---
url: /pt-pt/mod/host/cookbook-1.md
---

# x host - gestão da tabela de hosts local

O módulo `x host` é usado para gerir a relação de mapeamento entre hostnames locais e endereços IP, facilitando a resolução de nomes de domínio e os testes locais. Ele oferece funções para ver, adicionar, modificar e apagar mapeamentos de hostname.

::: warning
Atenção:
1. Todas as operações atuais do `x host` giram em torno do ficheiro `/etc/hosts`; alguns sistemas podem usar outros ficheiros para assumir a resolução de hostnames, e nesse caso o módulo `x host` pode não ter efeito.
2. Modificar o ficheiro `/etc/hosts` afeta o sistema inteiro e, por isso, exige permissões de sudo.
:::

## Ver os mapeamentos de hostname

Usa o comando `cat` para ver todos os mapeamentos atuais de hostname para endereço IP:

```bash
x host cat
```

Pode ser abreviado como

```bash
x host
```

## Obter o endereço IP de um hostname indicado

Usa o comando `get` para obter o endereço IP mapeado para um hostname indicado na configuração local:

```bash
x host get localhost
```

Isso devolve o endereço IP correspondente ao `localhost`. Tu podes trocar o `localhost` por qualquer hostname que queira consultar. Se o hostname não tiver mapeamento, nenhum resultado é devolvido. O comando vai pedir que tu digites um hostname, e tu podes usar `___x_cmd_host___advise_get_candidate` para obter uma lista de hostnames candidatos.

## Editar os mapeamentos de hostname

Usa o comando `ed` para adicionar, modificar ou apagar mapeamentos de hostname.

### Adicionar ou modificar mapeamentos

Usa o símbolo `=` para ligar o hostname ao endereço IP, por exemplo:

```bash
x host ed hub.x-cmd.com=192.168.3.1
```

Isso adiciona ou modifica o mapeamento de `hub.x-cmd.com` para apontar para `192.168.3.1`. Se `hub.x-cmd.com` já existir, o endereço IP dele será atualizado; caso contrário, um novo mapeamento será adicionado.

### Apagar mapeamentos

Usa o prefixo `-` para apagar o mapeamento de um hostname indicado:

```bash
x host ed -hub.x-cmd.com
```

Isso apaga o mapeamento de `hub.x-cmd.com`.

## Exemplos de uso

Estes são alguns exemplos de comandos `x host`:

::::ul
:::li Ver todos os mapeamentos
`x host cat`
:::

:::li Obter o IP do localhost
`x host get localhost`
:::

:::li Adicionar o mapeamento para hub.x-cmd.com
`x host ed hub.x-cmd.com=192.168.3.1`
:::

:::li Apagar o mapeamento de hub.x-cmd.com
`x host ed -hub.x-cmd.com`
:::
::::

Com o módulo `x host`, tu geres com facilidade os mapeamentos locais de hostname para endereço IP, simplificando a configuração de ambientes locais de desenvolvimento e teste.
