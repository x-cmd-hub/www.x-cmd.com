---
url: /ja/mod/eget/rate.md
---
# x eget rate

GitHub API のレート制限を表示


::: tip サポートされるのは GitHub のみです。api.github.com は残りのクォータを返す /rate_limit エンドポイントを提供しています。
GitLab / Codeberg はレート制限を HTTP レスポンスヘッダーでしか知らせる方法がなく、独立した照会エンドポイントがないためサポートされていません。

認証には EGET_GITHUB_TOKEN / GITHUB_TOKEN を使用します。
:::


## 使用例

GitHub API のレート制限を表示（残り / 上限 / リセット時刻）

```sh
x eget rate
```

既定の github と同じ短縮名

```sh
x eget rate gh
```

## 使用方法

```sh
x eget rate
```