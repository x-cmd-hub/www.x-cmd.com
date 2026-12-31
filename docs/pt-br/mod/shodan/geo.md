---
url: /pt-br/mod/shodan/geo.md
---
# x shodan geo

Enviar pings ou requisições DNS a partir de servidores em nuvem localizados em diferentes regiões geográficas.

## Exemplo

Consultas de ping para os hosts de destino 8.8.8.8 a partir de vários locais geográficos

```sh
x shodan geo ping 8.8.8.8
```

Consultas de ping para os hosts de destino 8.8.8.8 a partir de vários locais geográficos

```sh
x shodan geo geoping 8.8.8.8
```

Consultas DNS para o host de destino google.com a partir de vários locais geográficos

```sh
x shodan geo dns google.com
```

Consultas DNS para o host de destino google.com na nuvem

```sh
x shodan geo dns1 google.com
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | Fazer ping no host de destino a partir de vários locais geográficos (esta API provavelmente não funciona) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | Fazer ping no host de destino a partir de vários locais geográficos |
| [x shodan geo dns](#x-shodan-geo-dns) | Executar uma consulta DNS para o host de destino na nuvem |
| [x shodan geo dns1](#x-shodan-geo-dns1) | Executar uma consulta DNS para o host de destino a partir de vários locais geográficos |


### x shodan geo ping

Fazer ping no host de destino a partir de vários locais geográficos (esta API provavelmente não funciona)


- **Uso**:

```sh
x shodan geo ping <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

Fazer ping no host de destino a partir de vários locais geográficos


- **Uso**:

```sh
x shodan geo geoping <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

Executar uma consulta DNS para o host de destino na nuvem


- **Uso**:

```sh
x shodan geo dns <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | domínio |


### x shodan geo dns1

Executar uma consulta DNS para o host de destino a partir de vários locais geográficos


- **Uso**:

```sh
x shodan geo dns1 <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | domínio |
