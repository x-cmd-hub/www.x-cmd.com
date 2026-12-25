---
url: /pt-pt/mod/usb.md
---
# x usb

Ferramenta USB: três modos (x usb, x usb info, x usb ls), multiplataforma, cores TTY


::: tip Ferramenta USB com três modos:
- "x usb" (predefinição = sum): informações detalhadas do dispositivo + tabela compacta de dispositivos
- "x usb info": informações detalhadas do dispositivo USB em formato key:value

  (nome, fabricante, número de série, velocidade, ID de produto, ID de fabricante, versão do dispositivo, localização)
- "x usb ls": tabela compacta de dispositivos (DEVICE, VENDOR, SPEED, SERIAL)

Multiplataforma (macOS/Linux) com suporte a cores TTY.

A velocidade mostra rótulos legíveis: 12M (USB 1.1), 480M (USB 2.0),

5G (USB 3.0), 10G (USB 3.1/3.2).
:::


## Exemplos

Exemplo: mostrar a visão geral completa do USB (tabela info + ls)

```sh
x usb
```

Exemplo: mostrar apenas as informações do dispositivo USB

```sh
x usb info
```

Exemplo: listar dispositivos USB numa tabela compacta

```sh
x usb ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x usb sum](/pt-pt/mod/usb/sum.md) | Mostrar a visão geral completa do USB (equivalente a x usb). |
| [x usb info](/pt-pt/mod/usb/info.md) | Mostrar informações detalhadas do dispositivo USB em formato key:value. |
| [x usb ls](/pt-pt/mod/usb/ls.md) | Mostrar a tabela compacta de dispositivos USB. |
