---
url: /pt-pt/mod/git/sp.md
---
# x git sp

Principalmente para otimizar o acesso ao Bitbucket, Codeberg, GitHub e GitLab na China, incluindo nomes curtos e configuração de proxies

## Exemplos

Definir proxies http, https e socks5 para github, gitlab, codeberg e bitbucket, com o endereço localhost:9999; este é o cenário mais comum

```sh
x git sp setup localhost:9999

```

Mostrar o estado de configuração do provider de serviços atual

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | Inicializar os nomes curtos dos providers de serviços e definir o proxy |
| [x git sp cleanup](#x-git-sp-cleanup) | Limpar o conteúdo de setup |
| [x git sp status](#x-git-sp-status) | Mostrar o estado de configuração do provider de serviços atual |


### x git sp setup

Inicializar os nomes curtos dos providers de serviços e definir o proxy


- **Exemplos**:

Definir proxies http, https e socks5 para github, gitlab, codeberg e bitbucket, com o endereço localhost:9999; este é o cenário mais comum

```sh
x git sp setup localhost:9999

```

Configurar nomes curtos e proxies usando HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **Utilização**:

```sh
x git sp setup [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--http` |  | Configurar o proxy usando o protocolo http |
| `--ssh` |  | Configurar o proxy usando o protocolo SSH |
| `--proxy` |  | Configurar o proxy usando os protocolos http e SSH |


### x git sp cleanup

Limpar o conteúdo de setup


- **Utilização**:

```sh
x git sp cleanup
```

### x git sp status

Mostrar o estado de configuração do provider de serviços atual


- **Utilização**:

```sh
x git sp status
```