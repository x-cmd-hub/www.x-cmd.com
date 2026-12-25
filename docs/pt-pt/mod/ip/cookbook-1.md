---
url: /pt-pt/mod/ip/cookbook-1.md
---

<Terminal demo="/cookbook/mod/ip.1.en.json" size="large" />

# x ip (1) - obter o endereço IP local e as informações de rede

## Obter o endereço IP da rede local e o público

Sistemas operativos diferentes usam comandos diferentes para obter as informações do endereço IP local e, em alguns casos, tu podes até precisar instalar ferramentas extras com gestores de pacotes.

Para simplificar esse processo, o `x-cmd` oferece o comando `x ip`, que ajuda o utilizador a ter uma experiência consistente em todos os sistemas operativos.

::::ul
::: li Executa `x ip`

```sh
x ip
```

:::
::: li ![x ip](/pt-pt/image/mod/ip.1_1.webp)
:::
::::

Depois de executar esse comando, ele deteta e exibe automaticamente o teu endereço IP de rede local atual e o endereço IP público, para uma conferência rápida e confirmação do status da rede.

::: tip
Este comando deteta automaticamente o ambiente de rede atual, sem configuração manual nem instalação de ferramentas extras.
:::

## Obter a geolocalização do IP público

O `x ip` permite obter a localização geográfica de um endereço IP indicado através do serviço `ipinfo.io`.

Executar o comando a seguir exibe os dados de geolocalização do IP público da tua máquina, como país, cidade etc.

::::ul
::: li Geolocalização do teu IP público

```sh
x ip geolite
```

:::
::::

Além disso, tu podes consultar as informações de localização de qualquer outro endereço IP para analisar a distribuição geográfica das ligações de rede.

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

O `x ip` oferece uma função simples de varredura de IPs, para ajudar-te a detetar rápido os hosts ativos na mesma rede local.

Por exemplo, executar o comando a seguir varre todos os hosts ativos dentro da sub-rede `192.168.89.0/24` e exibe os endereços IP deles, adequado para descoberta de dispositivos e diagnóstico de rede local.

::::ul
::: li Varrer os hosts ativos na LAN

```sh
x ip map 192.168.89.0/24
```

:::
::: li ![x ip map](/pt-pt/image/mod/ip.1_2.webp)
:::
::::

::: tip
A função de varredura da rede local é adequada para sub-redes `/24` comuns. Para varrer outras redes, ajusta os parâmetros conforme a tua configuração de rede real.
:::

---
[Mais] Para saber mais sobre o módulo ip, visita o site oficial do x-cmd - x-cmd.com/mod/ip
