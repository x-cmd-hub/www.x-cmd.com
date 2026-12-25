---
url: /pt-pt/mod/wifi.md
---
# x wifi

Ferramenta WiFi: vários modos (x wifi, x wifi info, x wifi stat, x wifi scan, x wifi connect, ...), multiplataforma, cores TTY


::: tip Ferramenta WiFi com vários modos:
- "x wifi" (predefinição = sum): informações de hardware da interface + tabela de todas as redes disponíveis
- "x wifi info": informações de hardware do adaptador WiFi (tipo de cartão, MAC, firmware, modos PHY)
- "x wifi stat": tabela compacta de todas as redes disponíveis (atual + pesquisadas),

  rede atual marcada com *, como "x disk stat"
- "x wifi scan": pesquisar redes próximas com a coluna SAVED a mostrar redes conhecidas
- "x wifi connect": ligar-se a uma rede WiFi
- "x wifi enable/disable": ativar/desativar o WiFi
- "x wifi prefer": gerir redes guardadas/preferidas

Multiplataforma (macOS/Linux/Windows) com suporte a cor TTY.
:::


## Exemplos

Exemplo: mostrar a visão geral completa do WiFi (info + tabela de redes)

```sh
x wifi
```

Exemplo: forçar a atualização da cache, voltar a obter as informações do WiFi

```sh
x wifi info --fresh
```

Exemplo: mostrar a tabela de todas as redes disponíveis

```sh
x wifi stat
```

Exemplo: pesquisar redes WiFi próximas

```sh
x wifi scan
```

Exemplo: ligar-se a uma rede protegida

```sh
x wifi connect MyNetwork mypassword
```

Exemplo: listar as redes guardadas

```sh
x wifi prefer ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x wifi sum](/pt-pt/mod/wifi/sum.md) | Mostrar a visão geral completa do WiFi (igual a executar "x wifi"). |
| [x wifi info](/pt-pt/mod/wifi/info.md) | Informações de hardware do adaptador WiFi. Usa --simple para apenas interface/cartão/MAC/estado. |
| [x wifi stat](/pt-pt/mod/wifi/stat.md) | Tabela compacta de todas as redes disponíveis. Sinal colorido: verde/ciano/amarelo/vermelho. |
| [x wifi scan](/pt-pt/mod/wifi/scan.md) | Pesquisar redes próximas. Mostra SSID, PHY, canal, segurança, SAVED (*=conhecida), sinal. |
| [x wifi connect](/pt-pt/mod/wifi/connect.md) | Ligar-se ao WiFi por SSID. Fornece a palavra-passe para redes protegidas. |
| [x wifi enable](/pt-pt/mod/wifi/enable.md) | Ativar o WiFi. |
| [x wifi disable](/pt-pt/mod/wifi/disable.md) | Desativar o WiFi. |
| [x wifi prefer](/pt-pt/mod/wifi/prefer.md) | Gerir redes guardadas. ls: listar, forget &lt;SSID&gt;: remover. |
