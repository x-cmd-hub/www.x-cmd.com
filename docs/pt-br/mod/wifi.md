---
url: /pt-br/mod/wifi.md
---
# x wifi

Ferramenta WiFi: vários modos (x wifi, x wifi info, x wifi stat, x wifi scan, x wifi connect, ...), multiplataforma, cores TTY


::: tip Ferramenta WiFi com vários modos:
- "x wifi" (padrão = sum): informações de hardware da interface + tabela de todas as redes disponíveis
- "x wifi info": informações de hardware do adaptador WiFi (tipo de placa, MAC, firmware, modos PHY)
- "x wifi stat": tabela compacta de todas as redes disponíveis (atual + encontradas),

  rede atual marcada com *, como "x disk stat"
- "x wifi scan": buscar redes próximas com a coluna SAVED mostrando redes conhecidas
- "x wifi connect": conectar-se a uma rede WiFi
- "x wifi enable/disable": ativar/desativar o WiFi
- "x wifi prefer": gerenciar redes salvas/preferidas

Multiplataforma (macOS/Linux/Windows) com suporte a cor TTY.
:::


## Exemplo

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x wifi sum](/pt-br/mod/wifi/sum.md) | Mostrar a visão geral completa do WiFi (igual a executar "x wifi"). |
| [x wifi info](/pt-br/mod/wifi/info.md) | Informações de hardware do adaptador WiFi. Use --simple para apenas interface/cartão/MAC/estado. |
| [x wifi stat](/pt-br/mod/wifi/stat.md) | Tabela compacta de todas as redes disponíveis. Sinal colorido: verde/ciano/amarelo/vermelho. |
| [x wifi scan](/pt-br/mod/wifi/scan.md) | Pesquisar redes próximas. Mostra SSID, PHY, canal, segurança, SAVED (*=conhecida), sinal. |
| [x wifi connect](/pt-br/mod/wifi/connect.md) | Conectar-se ao WiFi por SSID. Forneça a senha para redes protegidas. |
| [x wifi enable](/pt-br/mod/wifi/enable.md) | Ativar o WiFi. |
| [x wifi disable](/pt-br/mod/wifi/disable.md) | Desativar o WiFi. |
| [x wifi prefer](/pt-br/mod/wifi/prefer.md) | Gerenciar redes salvas. ls: listar, forget &lt;SSID&gt;: remover. |
