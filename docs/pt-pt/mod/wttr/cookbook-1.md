---
url: /pt-pt/mod/wttr/cookbook-1.md
---

# x wttr - Visualizador de previsão do tempo

## Início rápido

O módulo `x wttr` obtém informações de previsão do tempo via `wttr.in`. Por defeito, ele deteta automaticamente o teu endereço IP e exibe o tempo da tua localização. Tu também podes especificar uma cidade ou outro local usando códigos de aeroporto (códigos IATA), coordenadas GPS ou códigos de região.

### Ver o tempo da localização atual

Basta executar `x wttr` para ver a previsão do tempo da tua localização atual:

```bash
x wttr
```

### Ver o tempo de um local específico

Para ver o tempo de outro local, basta adicionar o nome do local depois do comando. Por exemplo, para consultar o tempo em Zhongshan:

```bash
x wttr zhongshan
```

### Ver a fase da lua

O `x wttr` também pode exibir informações da fase da lua. Ele mostra a fase atual da lua por defeito, ou tu podes especificar uma data para ver a fase da lua daquela data:

```bash
x wttr moon  # Ver a fase atual da lua
x wttr moon@2024-03-08 # Ver a fase da lua em 8 de março de 2024
```

## Uso avançado

### Usar o parâmetro `--api` para requisições personalizadas

O `wttr.in` oferece parâmetros de API ricos. Tu podes usar o parâmetro `--api` para personalizar a tua requisição. Por exemplo, para ver o tempo de hoje:

```bash
x wttr --api ?1
```

### Usar o parâmetro `--unit` para definir as unidades

Tu podes usar o parâmetro `--unit` para definir globalmente as unidades de temperatura e velocidade do vento. Por defeito, o `x wttr` seleciona automaticamente as unidades adequadas com base na localização da tua requisição. Por exemplo, para usar Celsius e km/h:

```bash
x wttr --unit c,kmh
```

## Mais informações

O `wttr.in` oferece informações meteorológicas bem detalhadas, incluindo:

* Condições do tempo atuais
* Temperatura
* Umidade
* Velocidade e direção do vento
* Previsão do tempo para os próximos dias (3 dias por defeito)
* Tempo da manhã, do meio-dia, da tarde e da noite

Para mais informações, visita o [site oficial do wttr.in](https://wttr.in) ou nossa página inicial: [https://x-cmd.com](https://x-cmd.com)
