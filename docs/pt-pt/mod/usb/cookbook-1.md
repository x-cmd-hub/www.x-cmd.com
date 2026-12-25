---
url: /pt-pt/mod/usb/cookbook-1.md
---

# A velocidade dos dispositivos USB num relance, sem mais contas mentais entre 2.0 e 3.0

Verificar dispositivos USB no macOS — a saída do `ioreg` é praticamente ilegível. O `lsusb` é melhor, mas mostra as velocidades como valores crus. Tu vês `480000000` e tens de deduzir sozinho que aquilo é o 480Mbps do USB 2.0. Conta mental só para saber a velocidade em que um dispositivo está a executar.

O `x usb` rotula as velocidades diretamente como 12M, 480M, 5G, 10G — a resposta num relance.

## Início rápido

```bash
x usb          # detailed info + compact table (equivalent to x usb sum)
```

![x usb](/pt-pt/image/mod/usb.1_1.webp)

Três modos de saída:

- **`x usb`** (ou seja, **`x usb sum`**): informação detalhada + tabela compacta juntas, sem ficar a alternar entre elas
- **`x usb info`**: apenas informação detalhada, incluindo fabricante, nome do produto, versão do protocolo etc.
- **`x usb ls`**: apenas a tabela compacta — nome do dispositivo, fabricante, velocidade, serial

## Perguntas frequentes

### Q: Por que alguns dispositivos não mostram velocidade?

Dispositivos em barramentos internos (como o trackpad do MacBook, a câmara, o módulo Bluetooth) usam ligações USB internas que podem não reportar as velocidades USB padrão. Esses dispositivos talvez não apareçam com um valor de velocidade na lista — isso é normal. Se tu só se interessas pelas velocidades de discos externos ou hubs, basta ignorar esses dispositivos internos.

### Q: A que correspondem 12M, 480M, 5G, 10G?

São rótulos de velocidade legíveis por humanos: **12M** = USB 1.x/2.0 Full Speed (12 Mbps), **480M** = USB 2.0 Hi-Speed (480 Mbps), **5G** = USB 3.0/3.1 Gen 1 (5 Gbps), **10G** = USB 3.1 Gen 2/3.2 (10 Gbps). Não precisa de decorar números de versão do USB — basta olhar a velocidade.
