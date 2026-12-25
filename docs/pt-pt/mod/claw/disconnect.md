---
url: /pt-pt/mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

Desconectar de uma ou mais plataformas IM e parar a escuta de mensagens. Tem suporte a várias plataformas em simultâneo.

## Exemplos

Cenário: Desconectar temporariamente os grupos do WeChat, Telegram e Feishu mantendo o serviço em execução

```sh
x claw disconnect weixin telegram feishu:groups
```

Cenário: Desconectar apenas um grupo específico do Feishu sem afetar os demais

```sh
x claw disconnect feishu:oc_xxx
```

Cenário: Desconectar completamente todas as ligações do WeChat

```sh
x claw disconnect weixin
```

## Utilização

```sh
x claw disconnect <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Identificador da plataforma de mensagens, permitidos vários. Mesmo formato que connect: `im` ou `im:chatid`.

    Se o chatid for omitido, todas as ligações dessa plataforma serão desconectadas.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
