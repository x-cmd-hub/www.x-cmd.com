---
url: /pt-pt/mod/eget/assetfit.md
---
# x eget assetfit

Vista por asset — rotula cada asset com o respetivo rótulo fit


::: tip Uma linha por asset, com um único rótulo fit (e não vários rótulos unidos por `+`).
Três formas de rótulo:
  - `platform/<os>/<arch>` — uma única plataforma (por exemplo `platform/darwin/arm64`)
  - `platform/<os>/universal` — binário fat/universal genuíno (o nome contém o token `universal` ou ambos os tokens de arquitetura)
  - `runtime/<type>` ou `runtime/<type>/<arch>` — formato de pacote/interpretador (rpm/deb/dmg/whl/jar/pex/wasm)

Relação com `x eget fit`: fit é por slot (um asset por slot), assetfit é por asset (um rótulo por asset). A mesma release, cortes diferentes.

O yml predefinido é um array plano (os mesmos campos do tsv). `--verbose` envolve-o sob `eget/collectedAt/assets[]`.

Para ferramentas de estatísticas: cobertura por asset — que projetos fornecem que runtimes, quais têm binários universais, etc.
:::


## Exemplos

Rotular cada asset do ripgrep com o seu fit (slot de plataforma)

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip distribui .msi e .tar.xz, cada um marcado como plataforma ou runtime

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng distribui .wasm (marcado como runtime/wasm)

```sh
x eget assetfit quickjs-ng/quickjs
```

array yml plano (os mesmos campos do tsv)

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

yml envolvido (eget/collectedAt + assets[])

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## Utilização

```sh
x eget assetfit [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-t`, `--tag` | Especificar a tag de versão da release |
| `--pre-release` | Permitir versões preliminares (apenas quando --tag não é indicado) |
| `--verbose` | yml usa um invólucro (eget/collectedAt + assets[]) em vez de um array plano |
