---
url: /pt-pt/mod/eget/assetfit.md
---
# x eget assetfit

Visão por asset — rotula cada asset com seu rótulo fit


::: tip Uma linha por asset, com um único rótulo fit (não rótulos múltiplos unidos por `+`).
Três formas de rótulo:
  - `platform/<os>/<arch>` — uma única plataforma (por exemplo `platform/darwin/arm64`)
  - `platform/<os>/universal` — binário fat/universal genuíno (o nome contém o token `universal` ou ambos os tokens de arquitetura)
  - `runtime/<type>` ou `runtime/<type>/<arch>` — formato de pacote/intérprete (rpm/deb/dmg/whl/jar/pex/wasm)

Relação com `x eget fit`: fit é por slot (um asset por slot), assetfit é por asset (um rótulo por asset). Mesma release, fatias diferentes.

O yml padrão é um array plano (os mesmos campos do tsv). `--verbose` o envolve sob `eget/collectedAt/assets[]`.

Para ferramentas de estatísticas: cobertura por asset — quais projetos fornecem quais runtimes, quais têm binários universais, etc.
:::


## Exemplos

Rotular cada asset do ripgrep com seu fit (slot de plataforma)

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
| `-t`, `--tag` | Especificar a tag de versão do release |
| `--pre-release` | Permitir versões preliminares (somente quando --tag não é informado) |
| `--verbose` | yml usa um invólucro (eget/collectedAt + assets[]) em vez de um array plano |
