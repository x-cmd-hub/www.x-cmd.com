---
url: /pt-br/mod/hw.md
---
# x hw

Ferramenta de periféricos de hardware com três modos: x hw (padrão = sum), x hw info, x hw ls, x hw --fresh. Multiplataforma (macOS/Linux) com suporte a cores no TTY.

## Exemplo

Exemplo: Mostrar a visão geral completa dos periféricos (periféricos + rede)

```sh
x hw
```

Exemplo: Mostrar informações detalhadas dos periféricos

```sh
x hw info
```

Exemplo: Listar todos os periféricos em tabela compacta

```sh
x hw ls
```

Exemplo: Forçar a atualização do cache e mostrar a visão geral

```sh
x hw --fresh
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hw sum](/pt-br/mod/hw/sum.md) | Subcomando padrão (igual a executar apenas x hw). Mostra a tabela de visão geral dos periféricos e depois a tabela de interfaces de rede. |
| [x hw info](/pt-br/mod/hw/info.md) | Mostrar informações detalhadas dos periféricos no formato key:value. Seções: Bluetooth, Áudio, Câmera, Leitor de cartões, Bateria, Thunderbolt, HID. |
| [x hw ls](/pt-br/mod/hw/ls.md) | Mostrar tabela compacta de dispositivos com as colunas: TYPE, DEVICE, DETAIL. |
