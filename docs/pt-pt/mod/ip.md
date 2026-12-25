---
url: /pt-pt/mod/ip.md
---
# x ip

x ip é usado para consultar informações de endereços IP, incluindo o endereço IP local e a geolocalização de um endereço IP especificado

## Exemplos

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ip geolite](/pt-pt/mod/ip/geolite.md) | Obter a geolocalização de um endereço IP usando o site ipinfo.io |
| [x ip ls](/pt-pt/mod/ip/ls.md) | Listar todos os endereços IP desta máquina |
| [x ip info](/pt-pt/mod/ip/info.md) | Mostra os atributos de classificação do endereço IP. |
| [x ip c](/pt-pt/mod/ip/c.md) | Mostra as informações usando ifconfig(linux), ipconfig(windows). |
| [x ip a](/pt-pt/mod/ip/a.md) | Mostra as informações usando 'ip addr' |
| [x ip cidr](/pt-pt/mod/ip/cidr.md) | Mostra as informações relacionadas com CIDR |
| [x ip iter](/pt-pt/mod/ip/iter.md) | Iterar por todos os IPs da sub-rede |
| [x ip map](/pt-pt/mod/ip/map.md) | Descobrir endereços IP usando ICMP ping e tcping (por predefinição nas portas 22 e 80) |
| [x ip tps](/pt-pt/mod/ip/tps.md) | Descobrir portas usando pedidos tcp em paralelo |
