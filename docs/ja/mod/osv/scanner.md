---
url: /ja/mod/osv/scanner.md
---
# x osv scanner

osv-scanner で脆弱性をスキャン

## 使用例

osv-scanner で Python、Node.js などのプロジェクトをスキャン

```sh
x osv scanner project/dir/
```

osv-scanner で requirements.txt、package-lock.json などの特定のファイルをスキャンしてパッケージを確認

```sh
x osv scanner --lockfile requirements.txt
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | さまざまなメディアの依存関係をスキャンし、OSV データベースと照合します |
| [x osv scanner fix](#x-osv-scanner-fix) | [実験的] マニフェストおよび/またはロックファイルをスキャンして脆弱性を探し、修正のための変更を提案します |


### x osv scanner scan

さまざまなメディアの依存関係をスキャンし、OSV データベースと照合します


- **使用方法**:

```sh
x osv scanner scan
```

### x osv scanner fix

[実験的] マニフェストおよび/またはロックファイルをスキャンして脆弱性を探し、修正のための変更を提案します


- **使用方法**:

```sh
x osv scanner fix
```