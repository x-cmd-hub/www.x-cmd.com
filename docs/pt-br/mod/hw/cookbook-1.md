---
url: /pt-br/mod/hw/cookbook-1.md
---

# Entre por SSH em uma máquina desconhecida e um comando revela todos os periféricos

Você entra por SSH em uma máquina desconhecida e quer saber quais periféricos ela tem — Bluetooth, câmera, bateria, Thunderbolt... conferir um a um é tedioso. O system_profiler despeja um muro de texto, e as partes úteis ficam perdidas no meio.

O `x hw` reúne tudo de uma vez: tabela de resumo mais as interfaces de rede, para você ter uma leitura rápida do hardware da máquina. Conectou algo novo e não sabe se foi reconhecido? Rode `x hw ls` e confira.

## Início rápido

```bash
x hw          # resumo de periféricos + interfaces de rede
```

![x hw](/pt-br/image/mod/hw.1_1.webp)

O `x hw` oferece três modos de saída para necessidades diferentes:

- **Modo padrão**: tabela de resumo dos periféricos + lista de interfaces de rede, para uma varredura rápida do hardware da máquina
- **`x hw info`**: informações detalhadas dos periféricos no formato chave:valor, quando você precisa de parâmetros específicos
- **`x hw ls`**: tabela compacta com nomes de dispositivos e informações-chave, para confirmar se um dispositivo foi reconhecido

## Perguntas frequentes (FAQ)

### Q: Os dados são em tempo real?

Não inteiramente. Os dados do `system_profiler` ficam em cache por 1 dia, enquanto os dispositivos HID (teclado, mouse, trackpad) são obtidos em tempo real via `ioreg`. Se precisar dos dados mais recentes, use `x hw --fresh` para forçar a atualização.

### Q: Por que Linux e macOS mostram periféricos diferentes?

As duas plataformas usam fontes de dados diferentes. O macOS busca via `system_profiler` e `ioreg`, enquanto o Linux usa `/sys/class`, `bluetoothctl`, `pactl`, `ip link` e outras interfaces. Os tipos de periférico e os campos suportados variam entre plataformas — isso é determinado pelas interfaces subjacentes.
