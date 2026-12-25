---
url: /pt-pt/mod/hw.md
---
# x hw

Ferramenta de periféricos de hardware com três modos: x hw (predefinição = sum), x hw info, x hw ls, x hw --fresh. Multiplataforma (macOS/Linux) com suporte a cores no TTY.

## Exemplos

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

Exemplo: Forçar a atualização da cache e mostrar a visão geral

```sh
x hw --fresh
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hw sum](/pt-pt/mod/hw/sum.md) | Subcomando predefinido (igual a executar apenas x hw). Mostra a tabela de visão geral dos periféricos e depois a tabela de interfaces de rede. |
| [x hw info](/pt-pt/mod/hw/info.md) | Mostrar informações detalhadas dos periféricos no formato key:value. Secções: Bluetooth, Áudio, Câmara, Leitor de cartões, Bateria, Thunderbolt, HID. |
| [x hw ls](/pt-pt/mod/hw/ls.md) | Mostrar tabela compacta de dispositivos com as colunas: TYPE, DEVICE, DETAIL. |
