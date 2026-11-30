---
url: /mod/feishu/cookbook-1.md
---

# x feishu - Send Messages via Feishu Group Bot

## Initialize Configuration, Set Webhook URL

To start sending messages via Feishu group bot, you first need to get the Webhook URL. Please follow these steps:

::::ol
:::li Add Bot
In your Feishu group, click the "..." button in the upper right corner
:::

:::li Select Add Bot
Select "Add Bot"
:::

:::li Select Custom Bot
Select "Custom Bot"
:::

:::li Create and Get URL
After successful creation, you can find the webhook URL on the bot details page (note: select `v3` version bot)
:::
::::

After obtaining the Webhook URL, you can use the `init` command to paste the webhook URL into the designated position to quickly complete the initialization configuration.

```sh
x feishu init
```

**image demo**

Additionally, you can add the Webhook URL by running the following command:

```sh
x feishu --cfg webhook=<webhook_URL>
```

## Send Simple Text Messages

After completing the initialization configuration, you can easily send messages to the group chat by specifying the message type and content.

```sh
x feishu send --text "x-cmd new version released successfully"
```

**image demo**

## Send Rich Text Messages

Feishu bots support sending rich text messages containing text, images, links, etc.

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**image demo**

## Send Image Messages

You can send image messages via `image_key`. The `image_key` needs to be obtained through Feishu's image upload interface.

```sh
x feishu send --image --image_key <image_key>
```

**image demo**

## Send Share Group Card Messages

You can share group cards to Feishu groups.

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**image demo**

## Send Messages Using Different Group Bots

`x feishu` can choose different group bots to send messages as needed.

### Use `--webhook` Parameter

If you want to temporarily use another group bot's Webhook URL, you can use the `--webhook` parameter.

```sh
x feishu send --text --webhook <webhook> "A test"
```

**image demo**

### Use Configuration File Profile

Additionally, you can manage different group bots through configuration files.
First, create a Profile named `xbot` and save the specified `<webhook>` to this Profile:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

Then, you can send messages using the Webhook URL configured in the `xbot` Profile:

```sh
# `:` prefix is used to specify the Profile to use
x feishu :xbot send --text "A test"
```

**image demo**

Through this method, you can quickly switch to other bots without modifying the global configuration.

::: warning
Please remember to replace all `/image/mod/feishu.*.webp` with actual image paths and filenames.
:::
