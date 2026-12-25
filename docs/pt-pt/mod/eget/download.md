---
url: /pt-pt/mod/eget/download.md
---
# x eget download

Descarregar e instalar o binário — o comportamento predefinido; o subcomando pode ser omitido (`x eget <repo>`)

## Exemplos

Descarregar o binário predefinido para o diretório atual

```sh
x eget BurntSushi/ripgrep
```

Descarregar para um diretório específico

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Descarregar uma versão específica

```sh
x eget --tag v2.42.1 cli/cli
```

Descarga multiplataforma

```sh
x eget --system linux/amd64 cli/cli
```

Apenas descarregar, sem extrair

```sh
x eget --download-only cli/cli
```

## Utilização

```sh
x eget download [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--to` |  | Diretório de instalação (predefinição: diretório atual) |
| `-t`, `--tag` |  | Especificar a tag de versão |
| `-s`, `--system` |  | Especificar a plataforma de destino (por ex. linux/amd64, darwin/arm64) |
| `--speed-limit` |  | Limite de estagnação (bytes/s); abaixo disto durante N segundos, abortar e tentar novamente através do espelho (predefinição 50000) |
| `--speed-time` |  | Segundos de velocidade lenta sustentada antes de abortar e passar ao espelho (predefinição 5) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--download-only` | Descarregar apenas o arquivo para tmp, sem extrair |
| `--source` | Descarregar o tarball do código-fonte em vez do binário pré-compilado |
| `--pre-release` | Permitir versões preliminares |
| `--forge` | Especificar forge (github / gitlab / codeberg) |
| `-q`, `--quiet` | Modo silencioso |
| `--no-verify` | Ignorar a verificação SHA-256 |
| `--no-mirror` | Desativar o alojamento do eget; descarregar sempre diretamente |
