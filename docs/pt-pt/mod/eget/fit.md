---
url: /pt-pt/mod/eget/fit.md
---
# x eget fit

Roteamento para o melhor asset por slot (platform/* + runtime/*)


::: tip Uma linha por slot: `platform/<os>/<arch>` (6 slots: darwin/linux/win × arm64/x64),
mais `runtime/<type>` (independente de plataforma: pex whl jar pyz js sh py crate wasm),

mais `runtime/<type>/<x64|arm64>` (vinculado ao SO: rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node).

Slots vazios são descartados (sem linha para um slot que o projeto não distribui). Cada slot de runtime escolhe o menor asset.

Pontuação: platform/* usa BISCORING (0-100+, limiar=5); runtime/* é fixo em 0.

É o inverso de `x eget assetfit`: assetfit é por asset (um rótulo por asset), fit é por slot (um asset por slot).

Apenas diagnóstico — não afeta `download` / `use` / `snap` / `resolve`.
:::


## Exemplos

Melhor asset do ripgrep entre 6 plataformas + slots de runtime

```sh
x eget fit BurntSushi/ripgrep
```

Plataformas ausentes no h5i (slots vazios são descartados)

```sh
x eget fit h5i-dev/h5i
```

Saída yml (aninhada sob eget/collectedAt, para ferramentas de estatística)

```sh
x eget fit --yml BurntSushi/ripgrep
```

## Utilização

```sh
x eget fit [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-t`, `--tag` | Especificar a tag de versão do release |
| `--pre-release` | Permitir versões preliminares (somente quando --tag não é informado) |
