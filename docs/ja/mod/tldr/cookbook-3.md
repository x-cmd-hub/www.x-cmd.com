---
url: /ja/mod/tldr/cookbook-3.md
---

# tldr クライアントの生態系と選び方

x-cmd にはコマンドライン向けの tldr ビューアがいくつかありますが、設定の自由さやエコシステムの豊かさでは、tlrc のような公式クライアントのほうが多くの強みを持ちます。

## 公式に推奨される tldr クライアント

### tldr Web アプリケーション

https://tldr.inbrowser.app/

### tlrc: 公式 Rust クライアント

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### 公式 Python クライアント

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### 公式 npm クライアント

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## 上記のクライアントで x-cmd モジュールの TLDR を見る

```bash
x tldr --inject tlrc
```

## oh my x の公式 WeChat アカウントを検索

```bash
tldr
```
