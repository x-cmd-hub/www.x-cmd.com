---
url: /pt-pt/mod/hw/cookbook-1.md
---

# Entra por SSH numa máquina desconhecida e um comando revela todos os periféricos

Tu entras por SSH numa máquina desconhecida e queres saber quais periféricos ela tem — Bluetooth, câmara, bateria, Thunderbolt... conferir um a um é tedioso. O system_profiler despeja um muro de texto, e as partes úteis ficam perdidas no meio.

O `x hw` reúne tudo de uma vez: tabela de resumo mais as interfaces de rede, para tenhas uma leitura rápida do hardware da máquina. Conectou algo novo e não sabe se foi reconhecido? Executa `x hw ls` e verifica.

## Início rápido

```bash
x hw          # resumo de periféricos + interfaces de rede
```

![x hw](/pt-pt/image/mod/hw.1_1.webp)

O `x hw` oferece três modos de saída para necessidades diferentes:

- **Modo predefinido**: tabela de resumo dos periféricos + lista de interfaces de rede, para uma varredura rápida do hardware da máquina
- **`x hw info`**: informações detalhadas dos periféricos no formato chave:valor, quando tu precisas de parâmetros específicos
- **`x hw ls`**: tabela compacta com nomes de dispositivos e informações-chave, para confirmar se um dispositivo foi reconhecido

## Perguntas frequentes (FAQ)

### Q: Os dados são em tempo real?

Não inteiramente. Os dados do `system_profiler` ficam em cache por 1 dia, enquanto os dispositivos HID (teclado, rato, trackpad) são obtidos em tempo real via `ioreg`. Se precisares dos dados mais recentes, usa `x hw --fresh` para forçar a atualização.

### Q: Por que Linux e macOS mostram periféricos diferentes?

As duas plataformas usam fontes de dados diferentes. O macOS procura via `system_profiler` e `ioreg`, enquanto o Linux usa `/sys/class`, `bluetoothctl`, `pactl`, `ip link` e outras interfaces. Os tipos de periférico e os campos compatíveis variam entre plataformas — isso é determinado pelas interfaces subjacentes.
