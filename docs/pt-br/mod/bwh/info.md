---
url: /pt-br/mod/bwh/info.md
---
# x bwh info

Exibir informações detalhadas sobre sua VPS.

## Exemplo

Obter informações do VPS e imprimir no terminal

```sh
x bwh info get
```

Ver informações do VPS em execução

```sh
x bwh info live
```

Obter informações sobre o sistema VPS atualmente em uso e opcionalmente instalado

```sh
x bwh info availableos
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | Obter informações do VPS |
| [x bwh info live](#x-bwh-info-live) | Ver informações do VPS em execução |
| [x bwh info availableos](#x-bwh-info-availableos) | Obter informações sobre os sistemas VPS instalados e disponíveis |
| [x bwh info auditlog](#x-bwh-info-auditlog) | Retorna um array com o log de auditoria detalhado exibido em Audit Log no KiwiVM. |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | Quando você faz muitas chamadas de API em pouco tempo, a API do KiwiVM pode começar a descartar suas solicitações por alguns minutos. Esta chamada permite monitorar esse aspecto. |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | Retorna uma matriz bidimensional com as estatísticas de uso detalhadas exibidas em Detailed Statistics no KiwiVM. |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | Recuperar informações relacionadas a suspensões de serviço. |
| [x bwh info brief](#x-bwh-info-brief) | relatório breve do uso de dados e da próxima redefinição |


### x bwh info get

Obter informações do VPS


- **Uso**:

```sh
x bwh info get
```

### x bwh info live

Ver informações do VPS em execução


- **Uso**:

```sh
x bwh info live
```

### x bwh info availableos

Obter informações sobre os sistemas VPS instalados e disponíveis


- **Uso**:

```sh
x bwh info availableos
```

### x bwh info auditlog

Retorna um array com o log de auditoria detalhado exibido em Audit Log no KiwiVM.


- **Uso**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

Quando você faz muitas chamadas de API em pouco tempo, a API do KiwiVM pode começar a descartar suas solicitações por alguns minutos. Esta chamada permite monitorar esse aspecto.


- **Uso**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

Retorna uma matriz bidimensional com as estatísticas de uso detalhadas exibidas em Detailed Statistics no KiwiVM.


- **Uso**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

Recuperar informações relacionadas a suspensões de serviço.


- **Uso**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

relatório breve do uso de dados e da próxima redefinição


- **Uso**:

```sh
x bwh info brief
```