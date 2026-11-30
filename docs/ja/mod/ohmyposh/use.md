---
url: /ja/mod/ohmyposh/use.md
---
# x ohmyposh use

指定したテーマをグローバルに適用する


::: warning
古いバージョンの fish（おそらく 3.7 未満）では、oh-my-posh の設定ファイルのコードに問題がある可能性があります
:::


## 使用例

montys テーマをグローバルに適用する

```sh
x ohmyposh use montys
```

VSCode ターミナル環境で half-life テーマをグローバルに使用するように設定する

```sh
x ohmyposh use --vscode half-life
```

カスタム設定テーマをグローバルに適用する

```sh
x ohmyposh use <custom file path>
```

PowerShell 環境で 'montys' テーマを使用するように設定する

```sh
x ohmyposh use --shell powershell montys
```

## 使用方法

```sh
x ohmyposh use
```