---
url: /pt-br/mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

Conectar a uma ou mais plataformas IM e ativar o canal de escuta de mensagens. Suporta várias plataformas ao mesmo tempo.


::: tip
Garante automaticamente que o serviço em segundo plano do IM correspondente já esteja iniciado antes de conectar. O serviço em segundo plano é iniciado automaticamente na conexão e interrompido na desconexão.
:::

::: tip
Ao conectar a um grupo do Feishu, o chatid é o ID do grupo que começa com oc_. Use `x feishu group ls` para listar os grupos disponíveis e seus IDs. Certifique-se de que o aplicativo Feishu está configurado primeiro (x feishu init).
:::

::: tip
Ver as conexões ativas com `x claw connect --ls`
:::


## Exemplo

Cenário: com o serviço em execução, conectar WeChat, Telegram e todos os grupos do Feishu de uma só vez

```sh
x claw connect weixin telegram feishu:groups
```

Cenário: conectar a um grupo específico do Feishu sob demanda (por exemplo, para uma discussão em particular)

```sh
x claw connect feishu:oc_xxx
```

Cenário: conectar apenas o WeChat, adequado para configurações de plataforma única

```sh
x claw connect weixin
```

Cenário: verificar quais conexões de IM estão ativas no momento

```sh
x claw connect --ls
```

## Uso

```sh
x claw connect [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Identificador de plataforma IM, vários são permitidos. O formato é `im` ou `im:chatid`.
weixin, telegram, qywx podem ser usados diretamente; feishu requer chatid, por exemplo `feishu:groups` ou `feishu:oc_xxx`.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ls` | Lista as conexões ativadas atualmente |
