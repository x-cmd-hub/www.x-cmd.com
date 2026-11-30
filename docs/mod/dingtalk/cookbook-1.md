---
url: /mod/dingtalk/cookbook-1.md
---

# x dingtalk - Send Messages via DingTalk Group Bot

## Initialize Configuration, Set Webhook URL

To start sending messages via DingTalk group bot, you first need to get the Webhook URL. Please follow these steps:

::::ul
:::li Add Bot
In your DingTalk group, click the "..." button in the upper right corner
:::

:::li Select Smart Group Assistant
Select "Smart Group Assistant" -> "Add Bot"
:::

:::li Create Custom Bot
Select "Custom Bot" and follow the prompts to complete the creation. After successful creation, you can find the webhook URL on the bot details page
:::
::::

After obtaining the Webhook URL, you can use the `init` command to paste the webhook URL into the designated position to quickly complete the initialization configuration.

```sh
x dingtalk init
```

**image demo**

Additionally, you can add the Webhook URL by running the following command:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## Send Simple Text Messages

After completing the initialization configuration, you can easily send messages to the group chat by specifying the message type and content.

```sh
x dingtalk send --text "x-cmd new version released successfully"
```

**image demo**

## Send Markdown Messages

If you want to send messages in a more formatted way, you can use Markdown format.

```sh
x dingtalk send --markdown --title "x-cmd New Version Release" "## ✅ x-cmd new version v1.0.0 released successfully <at>all</at>\nUsers who have installed **x-cmd**, quickly use `x upgrade` to upgrade!\n>Website: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
Note: DingTalk's Markdown syntax may differ slightly from other platforms. `@all` needs to use `<at>all</at>` or similar syntax.
:::

**image demo**

## Send Link Messages

DingTalk also supports sending link messages, making it convenient for users to quickly access related resources.

```sh
x dingtalk send --link \
  --title "x-cmd Official Website" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "Welcome to x-cmd official website!"
```

**image demo**

## Send Rich Text Messages (ActionCard)

DingTalk rich text messages are usually presented in ActionCard form, which can include interactive elements like buttons.

```sh
x dingtalk send --sing_action \
  --title "x-cmd New Version Release" \
  --text "x-cmd has released a new version, go upgrade now!" \
  --btn "View Details" "https://x-cmd.com"
```

::: tip
This demonstrates a single-button ActionCard. You can also use `--multi_action` to send multi-button ActionCards.
:::

**image demo**

## Send Messages Using Different Group Bots

`x dingtalk` also supports sending messages using different group bots, similar to `x qywx`. You can use the `--webhook` parameter to temporarily specify a webhook URL, or manage multiple bots through configuration files. (The configuration file part is the same as qywx, you can refer to the qywx chapter.)

Through the above steps, you can easily use `x dingtalk` to send various types of messages to your DingTalk groups. Remember to replace the example image paths with actual valid image links.
