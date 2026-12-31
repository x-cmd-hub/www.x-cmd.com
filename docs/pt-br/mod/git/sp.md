---
url: /pt-br/mod/git/sp.md
---
# x git sp

Principalmente para otimizar o acesso a Bitbucket, Codeberg, GitHub e GitLab na China, incluindo nomes curtos e configuração de proxies

## Exemplo

Definir proxies http, https e socks5 para github, gitlab, codeberg e bitbucket, com o endereço localhost:9999；Este é o cenário mais comum

```sh
x git sp setup localhost:9999

```

Exibir o status de configuração do provedor de serviços atual

```sh
x git sp status

```

Limpar o conteúdo de setup

```sh
x git sp cleanup
```

Configurar nomes curtos e proxies usando HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | Inicializar os nomes curtos dos provedores de serviços e definir o proxy |
| [x git sp cleanup](#x-git-sp-cleanup) | Limpar o conteúdo de setup |
| [x git sp status](#x-git-sp-status) | Exibir o status de configuração do provedor de serviços atual |


### x git sp setup

Inicializar os nomes curtos dos provedores de serviços e definir o proxy


- **Exemplo**:

Definir proxies http, https e socks5 para github, gitlab, codeberg e bitbucket, com o endereço localhost:9999；Este é o cenário mais comum

```sh
x git sp setup localhost:9999

```

Configurar nomes curtos e proxies usando HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **Uso**:

```sh
x git sp setup [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--http` |  | Configurar o proxy usando o protocolo http |
| `--ssh` |  | Configurar o proxy usando o protocolo SSH |
| `--proxy` |  | Configurar o proxy usando os protocolos http e SSH |


### x git sp cleanup

Limpar o conteúdo de setup


- **Uso**:

```sh
x git sp cleanup
```

### x git sp status

Exibir o status de configuração do provedor de serviços atual


- **Uso**:

```sh
x git sp status
```