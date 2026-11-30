---
url: /ja/mod/worker/info.md
---
# x worker info

ワーカーの詳細を表示する


::: tip
出力には PID、起動時間、状態（ongoing/done）が含まれます。worker がまだ動いているかスクリプトで判定するのに便利です
:::


## 使用方法

```sh
x worker info [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--ns` |  | 名前空間を指定する |
| `--name` |  | ワーカー名を指定する |
