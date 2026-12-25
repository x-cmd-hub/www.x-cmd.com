---
url: /pt-pt/mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

Conectar a uma ou mais plataformas IM e ativar o canal de escuta de mensagens. Tem suporte a várias plataformas em simultâneo.


::: tip
Garante automaticamente que o serviço em segundo plano do IM correspondente já está iniciado antes de conectar. O serviço em segundo plano é iniciado automaticamente na ligação e interrompido ao desconectar.
:::

::: tip
Ao conectar a um grupo do Feishu, o chatid é o ID do grupo que começa por oc_. Usa `x feishu group ls` para listar os grupos disponíveis e os respetivos IDs. Certifica-te primeiro de que a aplicação Feishu está configurada (x feishu init).
:::

::: tip
Ver as ligações ativas com `x claw connect --ls`
:::


## Exemplos

Cenário: com o serviço em execução, conectar o WeChat, o Telegram e todos os grupos do Feishu de uma só vez

```sh
x claw connect weixin telegram feishu:groups
```

Cenário: conectar a um grupo específico do Feishu a pedido (por exemplo, para uma discussão em particular)

```sh
x claw connect feishu:oc_xxx
```

Cenário: conectar apenas o WeChat, adequado para configurações de plataforma única

```sh
x claw connect weixin
```

Cenário: verificar que ligações de IM estão ativas no momento

```sh
x claw connect --ls
```

## Utilização

```sh
x claw connect [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Identificador de plataforma IM, são permitidos vários. O formato é `im` ou `im:chatid`.
weixin, telegram, qywx podem ser usados diretamente; feishu requer chatid, por exemplo `feishu:groups` ou `feishu:oc_xxx`.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ls` | Lista as ligações atualmente ativas |
