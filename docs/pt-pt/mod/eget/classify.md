---
url: /pt-pt/mod/eget/classify.md
---
# x eget classify

Lê o JSON do release a partir do stdin e rotula cada asset com o seu fit (operador apenas-stdin)


::: tip Mesma origem pelo stdin que `x eget parse`: lê o JSON do release e emite um rótulo fit por asset.
As formas de rótulo correspondem a `x eget assetfit`:
  - `platform/<os>/<arch>` — plataforma única
  - `platform/<os>/universal` — binário fat/universal genuíno
  - `runtime/<type>` ou `runtime/<type>/<arch>` — formato de pacote/interpretador

`--json` / `--yml` adicionam dois campos opcionais: `sha256` (do asset irmão `<name>.sha256`), `sig` (de `<name>.sig` / `.asc` / `.minisig`).

`--tsv` tem apenas 5 colunas (sem sha256/sig), ideal para canalizar para `awk` / `column`; usa `--json` / `--yml` quando precisares de cobertura de assinatura ou hash.
:::

::: tip Executa exatamente o mesmo classificador awk que `x eget assetfit` (`lib/awk/share.awk` + `lib/awk/assetfit.awk`) — apenas a origem da entrada muda da API do GitHub para JSON em bruto no stdin.
Assim `x eget classify --json < release.json` produz o mesmo formato (sem envelope) que `x eget assetfit --json --yml` — é o alvo de alinhamento do porte para TypeScript de `lib/ts/AssetReport.ts`.
:::


## Exemplos

Rotular cada asset com o seu fit (TSV de 5 colunas: name / url / size / digest / fit)

```sh
< release.json x eget classify --tsv
```

Encadeado: asset fornece o JSON e classify acrescenta fit + sha256/sig

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

Encontrar todos os assets em formato runtime (rpm/deb/whl/wasm, etc.)

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## Utilização

```sh
x eget classify [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Um objeto por asset: `{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | TSV de 5 colunas: `name \t url \t size \t digest \t fit` (com cabeçalho) |
| `--yml` | Array yml plano, com o mesmo formato de --json |
| `--tty` | Predefinição quando stdout é um tty: tabela de 5 colunas |
| `--auto` | Escolher automaticamente tty ou tsv conforme o stdout |
