---
url: /pt-br/mod/ip.md
---
# x ip

x ip é usado para consultar informações de endereço IP, incluindo o endereço IP local e a geolocalização de um endereço IP especificado

## Exemplo

Listar todos os endereços IP desta máquina

```sh
x ip
```

Obter a geolocalização do endereço IP atual

```sh
x ip geolite
```

Obter a geolocalização do endereço IP 8.8.8.8

```sh
x ip geolite 8.8.8.8
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ip geolite](/pt-br/mod/ip/geolite.md) | Obter a geolocalização de um endereço IP usando o site ipinfo.io |
| [x ip ls](/pt-br/mod/ip/ls.md) | Listar todos os endereços IP desta máquina |
| [x ip info](/pt-br/mod/ip/info.md) | Exibe os atributos de classificação do endereço IP. |
| [x ip c](/pt-br/mod/ip/c.md) | Exibe as informações usando ifconfig(linux), ipconfig(windows). |
| [x ip a](/pt-br/mod/ip/a.md) | Exibe as informações usando 'ip addr' |
| [x ip cidr](/pt-br/mod/ip/cidr.md) | Exibe as informações relacionadas ao CIDR |
| [x ip iter](/pt-br/mod/ip/iter.md) | Iterar todos os IPs da sub-rede |
| [x ip map](/pt-br/mod/ip/map.md) | Descobrir endereços IP usando ICMP ping e tcping (padrão para as portas 22 e 80) |
| [x ip tps](/pt-br/mod/ip/tps.md) | Descobrir portas usando requisições tcp em paralelo |
