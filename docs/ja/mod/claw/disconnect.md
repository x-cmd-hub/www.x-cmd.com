---
url: /ja/mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

指定した IM プラットフォームとの接続を切断し、メッセージ監視を停止します。複数のプラットフォームを同時に切断できます。

## 使用例

シナリオ: サービスを維持したまま WeChat・Telegram・Feishu のグループを一時的に切断します

```sh
x claw disconnect weixin telegram feishu:groups
```

シナリオ: 他のグループに影響せず、特定の Feishu グループのみ切断します

```sh
x claw disconnect feishu:oc_xxx
```

シナリオ: WeChat のすべての接続を完全に切断します

```sh
x claw disconnect weixin
```

## 使用方法

```sh
x claw disconnect <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | IM プラットフォーム識別子。複数指定可。connect と同じ形式: `im` または `im:chatid`。

    chatid を省略すると、そのプラットフォームのすべての接続が切断されます。
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
