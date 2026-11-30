---
url: /ja/mod/root/dotconfig.md
---
# x root dotconfig

chezmoi などのツールによるグローバル同期を簡単にするため、x-cmd のモジュール設定を ~/.config に対応させる

## 使用例

dotconfig リンクを有効化して、設定を ~/.config/x-cmd-cfg へ移動する

```sh
x root dotconfig activate
```

dotconfig リンクの現在の状態を確認する

```sh
x root dotconfig status
```

dotconfig が有効かどうかを確認する

```sh
x root dotconfig isactivated
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | dotconfig リンクを有効化して、設定ディレクトリを ~/.config/x-cmd-cfg へ移動し、シンボリックリンクを作成する |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | dotconfig リンクが有効かどうかを確認する |
| [x root dotconfig status](#x-root-dotconfig-status) | dotconfig リンクの現在の状態を表示する |


### x root dotconfig activate

dotconfig リンクを有効化して、設定ディレクトリを ~/.config/x-cmd-cfg へ移動し、シンボリックリンクを作成する


- **使用方法**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

dotconfig リンクが有効かどうかを確認する


- **使用方法**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

dotconfig リンクの現在の状態を表示する


- **使用方法**:

```sh
x root dotconfig status
```