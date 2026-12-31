---
url: /pt-br/mod/ip/cookbook-1.md
---

<Terminal demo="/cookbook/mod/ip.1.en.json" size="large" />

# x ip (1) - obter o endereço IP local e as informações de rede

## Obter o endereço IP da rede local e o público

Sistemas operacionais diferentes usam comandos diferentes para obter as informações do endereço IP local e, em alguns casos, você pode até precisar instalar ferramentas extras com gerenciadores de pacotes.

Para simplificar esse processo, o `x-cmd` oferece o comando `x ip`, que ajuda o usuário a ter uma experiência consistente em todos os sistemas operacionais.

::::ul
::: li Rode `x ip`

```sh
x ip
```

:::
::: li ![x ip](/pt-br/image/mod/ip.1_1.webp)
:::
::::

Depois de rodar esse comando, ele detecta e exibe automaticamente o seu endereço IP de rede local atual e o endereço IP público, para uma conferência rápida e confirmação do status da rede.

::: tip
Este comando detecta automaticamente o ambiente de rede atual, sem configuração manual nem instalação de ferramentas extras.
:::

## Obter a geolocalização do IP público

O `x ip` permite obter a localização geográfica de um endereço IP indicado através do serviço `ipinfo.io`.

Rodar o comando a seguir exibe os dados de geolocalização do IP público da sua máquina, como país, cidade etc.

::::ul
::: li Geolocalização do seu IP público

```sh
x ip geolite
```

:::
::::

Além disso, você pode consultar as informações de localização de qualquer outro endereço IP para analisar a distribuição geográfica das conexões de rede.

::::ul
::: li Geolocalização de um IP específico

```sh
x ip geolite 8.8.8.8
x ip geolite 185.199.108.153
```

:::
::::

::: tip
IPs de servidores DNS públicos comuns também podem ser usados para testar o serviço de consulta de geolocalização, como o `8.8.8.8` do Google e o `185.199.108.153` do GitHub.
:::

## Listar os hosts ativos na mesma rede

O `x ip` oferece uma função simples de varredura de IPs, para ajudar você a detectar rápido os hosts ativos na mesma rede local.

Por exemplo, rodar o comando a seguir varre todos os hosts ativos dentro da sub-rede `192.168.89.0/24` e exibe os endereços IP deles, adequado para descoberta de dispositivos e diagnóstico de rede local.

::::ul
::: li Varrer os hosts ativos na LAN

```sh
x ip map 192.168.89.0/24
```

:::
::: li ![x ip map](/pt-br/image/mod/ip.1_2.webp)
:::
::::

::: tip
A função de varredura da rede local é adequada para sub-redes `/24` comuns. Para varrer outras redes, ajuste os parâmetros conforme a sua configuração de rede real.
:::

---
[Mais] Para saber mais sobre o módulo ip, visite o site oficial do x-cmd - x-cmd.com/mod/ip
