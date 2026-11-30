---
url: /ja/start/china-boost.md
---

# 中国向けユーザー体験の最適化

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

ユーザー体験を中国国内でより良いものにするため、多くの作業が行われました:

::::ul
:::li 中英バイリンガル対応
ログに加えて、すべてのヘルプ文書とデモに中国語と英語のバイリンガル版を用意しており、理解と利用が容易になっています。既定の言語は環境に応じて自動的に切り替わります。

トラブルシューティングを容易にするため、ログは一律英語で記録されます。解決策が複数の言語に関わる可能性があるため、英語のログを使えば、あなたがどの言語で探していても、より網羅的な検索結果を得られます。英語のログを貼り付けるだけで、候補となる解決策を見落とすことはありません。
:::

:::li 中国ミラーの高速化
公開されているすべてのインデックスメタデータファイルは同時に中国国内でも配布され、必要なリソースのダウンロード速度を確保しています。
:::

:::li 2 つのプラットフォーム向けバイナリパッケージの公開
バイナリパッケージは国際的には GitHub へ公開され、同時に中国国内でも codeberg.org や NPM へ公開されるため、中国のユーザーも高速なダウンロードを利用できます。
:::

:::li リソースのパッケージ化とホスティング
[tldr](/ja/mod/tldr.md) のように再パッケージされた外部リソースについては、中国リージョンのミラーを提供し、ダウンロード速度をさらに高めています。
:::

:::li 便利なミラーソースとプロキシの設定ツール
[apt](/ja/mod/apt.md)、[apk](/ja/mod/apk.md)、[brew](/ja/mod/brew.md) などのモジュールは、中国国内ミラー（清華大学ミラーなど）を設定するためのミラーサブコマンドを備えています。設定ファイルを手で書き換える必要がないため、手順も単純になります。さらに、モジュール内のプロキシサブコマンドなら、アプリケーションごとのプロキシも簡単に設定できます。
:::
::::

## 体験の最適化が有効になっているか確認するには

通常、<u>体験の最適化は X-CMD のインストール時にネットワークと現在の環境構成を判定することで自動的に有効になります</u>。有効になっていない場合は、次の方法で確認できます。

::::ul
:::li 言語の設定
**ヘルプ文書、データ情報、補完候補は中国語を優先します**: `lang` モジュールが制御します

```sh
# 現在の優先言語を表示
x lang get
# 優先言語を中国語に設定
x lang use zh
```
:::

:::li ダウンロードソースの設定
**X-CMD のバイナリパッケージ、外部情報、インデックスソースファイルは中国内のダウンロードミラーを使用します**: `websrc` モジュールが制御します

```sh
# 現在のダウンロードソースを表示
x websrc
# ダウンロードソースを中国国内ミラーに設定
x websrc use cn
```
:::
::::

## まだ取り組みの途中です

ダウンロードソースを指すソフトウェアの内部コード（Terraform プラグインのダウンロードなど）は、アクセスに問題が起きる場合があります。ソースコードを変更して再コンパイルする方法や、システムレベルで証明書を変更してリダイレクトする方法でも解決できますが、これらの手段は介入が強すぎ、現時点では取り入れていません。

例えば [asdf](/ja/mod/asdf.md) は github に依存しています。`http_proxy` で現在のシェル環境のプロキシを設定するほかに、`x asdf proxy set` コマンドで asdf のプロキシを設定することもできます。今後は、ユーザーが `x asdf` を使うとき、x-cmd がプロキシ設定ファイルを自動的に読み込み、asdf をプロキシ経由で利用します。

## つながるコミュニティへ

中国のソフトウェアサプライチェーンには、まだ大きな改善の余地があります。全員が WeChat グループに参加して議論に参加することを歓迎します。

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">x-cmd ユーザー交流</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">スキャンしてアシスタントを追加し、認証を完了すると x-cmd ユーザー交流に参加し、利用体験やベストプラクティスを共有できます</td>
            <td class="table-border-right">x-cmd の購読アカウントが、x-cmd 公式サイトから新しい記事を定期的に公開しています</td>
        </tr>
    </tbody>
</table>
