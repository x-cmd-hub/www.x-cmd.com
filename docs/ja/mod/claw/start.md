---
url: /ja/mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

x claw のバックグラウンドサービスを開始する


::: tip x-claw-service デーモンのみを開始し、IM プラットフォームは自動的に接続されません。
起動後、`x claw connect <im>` で好きなプラットフォームに接続できます。例:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    有効な IM チャットがある場合、サービスハートビートが接続を維持します。



    ない場合は、推奨される準備できたプラットフォームがログに出力されます。
:::


## 使用例

シナリオ: claw のバックグラウンドサービスを開始する

```sh
x claw start
```

シナリオ: サービス開始後に WeChat を手動で接続する

```sh
x claw connect weixin
```

シナリオ: サービス開始後にすべての Feishu グループを手動で接続する

```sh
x claw connect feishu:groups
```

## 使用方法

```sh
x claw start
```