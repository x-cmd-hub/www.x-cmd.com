---
url: /mod/telegram/cookbook-1.md
---

# x telegram - Send Messages via Telegram Group Bot

## Initial Configuration: Setting Up Bot Token and Chat ID

To start sending messages via Telegram bot, you first need to obtain your Bot Token and Chat ID. Follow these steps:

::::ol
:::li Create Telegram Bot
Search for `BotFather` in Telegram and follow its instructions to create a new Bot. You will receive a unique Bot Token
:::

:::li Get Chat ID
You can use some online tools or the Telegram Bot API to get the Chat ID of your target group or channel. Chat ID is a number used to identify your target group or channel
:::
::::

After obtaining the Bot Token and Chat ID, you can use the `init` command or `--cfg` command to complete the initial configuration. The `init` command will guide you through entering information step by step.

```sh
x telegram init
```

**image demo**

::: tip
You can also directly use the --cfg command to add Bot Token and Chat ID
:::

You can also directly use the `--cfg` command to add Bot Token and Chat ID:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## Send Simple Text Messages

After completing the initial configuration, you can send simple text messages:

```sh
x telegram send --text "x-cmd new version released successfully"
```

**image demo**

## Send Image Messages

To send image messages, you need to specify the image file path:

```sh
x telegram send --image --file_path ./image.jpg
```

**image demo**

## Send Other Message Types

`x telegram` supports sending various types of messages, including: video, audio, documents, etc. Please refer to `x telegram --help` for complete command list and parameter descriptions. For example, to send video:

```sh
x telegram send --video --file_path ./video.mp4
```

## Use Different Bots or Groups to Send Messages

`x telegram` can manage configurations for multiple bots and groups.

### Using `--token` and `--chat_id` Parameters

You can temporarily specify different Bot Tokens and Chat IDs to send messages:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "A test message"
```

**image demo**

### Using Configuration Profile

Similar to `qywx`, you can create configuration profiles to manage multiple bots and groups.

First, create a Profile named `mybot` and save the Bot Token and Chat ID to this Profile:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

Then, you can send messages using the `mybot` Profile:

```sh
x telegram :mybot send --text "A test message from mybot"
```

**image demo**

::: warning
Remember to replace `<your_bot_token>` and `<your_chat_id>` with your actual Bot Token and Chat ID
:::
