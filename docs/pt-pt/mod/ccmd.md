---
url: /pt-pt/mod/ccmd.md
---
# x ccmd

Armazena em cache os resultados da execução de comandos para evitar voltar a executar comandos

demorados.

Permite definir o tempo de expiração da cache (formato n[smhdw]), com invalidação e atualização

automáticas.

Ideal para operações lentas como curl ou consultas complexas.


::: tip **Execução predefinida**: `x ccmd -- <command>` armazena em cache diretamente a saída do
comando

**Unidades de tempo**: s(segundo), m(minuto), h(hora), d(dia), s(semana) - predefinição 1d

**Exemplo**: `x ccmd 1h -- curl https://api.example.com/data`



**Nota**: o separador -- é obrigatório ao usar o subcomando exec, para separar os

argumentos do ccmd do comando a executar
:::


## Exemplos

Exemplo: armazenar em cache o resultado do comando ls (predefinição: 1 dia)

```sh
x ccmd -- ls -la
```

Exemplo: armazenar em cache um pedido HTTP durante 1 hora

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

Exemplo: armazenar em cache uma consulta de geolocalização de IP durante 30 minutos

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

Exemplo: ver o caminho da cache do comando curl

```sh
x ccmd which curl
```

Exemplo: limpar a cache do comando curl

```sh
x ccmd invalidate curl
```

Exemplo: limpar todas as caches

```sh
x ccmd clear
```

Exemplo: usar um diretório de cache personalizado

```sh
x ccmd setup /tmp/my-cache
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ccmd which](/pt-pt/mod/ccmd/which.md) | Ver o caminho do ficheiro de cache para o comando especificado |
| [x ccmd clear](/pt-pt/mod/ccmd/clear.md) | Limpar todos os ficheiros de cache |
| [x ccmd invalidate](/pt-pt/mod/ccmd/invalidate.md) | Invalidar a cache do comando especificado, será regenerada na próxima execução |
| [x ccmd setup](/pt-pt/mod/ccmd/setup.md) | Definir um diretório de cache personalizado (por defeito usa o diretório temporário do sistema) |
| [x ccmd teardown](/pt-pt/mod/ccmd/teardown.md) | Limpar e remover a configuração de diretório de cache personalizado |
| [x ccmd exec](/pt-pt/mod/ccmd/exec.md) | Executar o comando e armazenar o resultado em cache (subcomando predefinido) |
| [x ccmd v1](/pt-pt/mod/ccmd/v1.md) | Interface da API v1 (utilização interna) |
| [x ccmd _x_cmd_advise_json](/pt-pt/mod/ccmd/_x_cmd_advise_json.md) | Gerar o JSON do advise (utilização interna) |
