---
url: /ja/mod/plwr/cookbook-1.md
---

# ウェブページをスクリーンショットする方法

最近、気になるサイトをソーシャルメディアで共有したくなりました。サイトによっては外部リンクを正しく認識しません。画像なら要点をすぐ見られ、メモにも向きます。そこで、ウェブページを画像にして共有する手軽な方法が必要になりました。

ウェブページを画像にする方法を、三つの場面に分けて書きます。

## x-cmd のコマンドライン: `x plwr shot`

Playwright を使った方法です。

## いちばん簡単な方法 -- ブラウザ拡張

まとめて処理しなくてよいなら、ブラウザ拡張がいちばん簡単です。

いま使っているのは GoFullPage です。

ブラウザ拡張は、ブラウザの設定（たとえばプロキシ）もそのまま使えます。一方、`x plwr shot` は今のブラウザ設定を使いません。

どのブラウザ拡張でも、入れる前に求める権限をよく見てください。

## その他のオンライン変換

次のサイトには広告があります。プライバシーにも注意してください。

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): 細かいパラメータ設定がある
- [i2img](https://www.i2img.com/url-to-image): 800px、1280px、1440px に対応し、jpeg、png、webp を選べる

自分で検索してもかまいません。

- DuckDuckGo で [webpage to picture を検索](https://duckduckgo.com/?q=webpage+to+picture)
- Bing で [webpage to picture を検索](https://www.bing.com/search?q=webpage+to+picture)

## 採用しなかったその他の方法

採用しなかったのは、使えないとか悪いという意味ではありません。まだ試しておらず、プロジェクトの品質もそれ以上見ていないだけです。

この種の方法には HTML をきちんと描画することが必要で、そのためには主流で広く使われているブラウザの枠組みが要ります。古すぎるものや、あまり使われていないものは、細部で問題が出ます。

そのため、Qt WebKit ベースの CutyCapt は使いませんでした。

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
