---
url: /mod/discord/cookbook-1.md
---

# x discord - Send Messages via Discord Group Bot

## Initialize Configuration, Set Webhook URL

To start sending messages via Discord group bot, you first need to get the Webhook URL. Please follow these steps:

::::ol
:::li Enter Channel Settings
In your Discord server, find the channel where you want to send messages
:::

:::li Open Settings
Click the gear icon (settings) in the upper right corner of the channel
:::

:::li Create Webhook
Select "Webhook" in the left menu -> Click "Create Webhook"
:::

:::li Configure and Save
Set a name and avatar for your Webhook (optional), then click "Create". You will see the generated Webhook URL
:::
::::

After obtaining the Webhook URL, you can use the `init` command to paste the webhook URL into the designated position to quickly complete the initialization configuration.

```sh
x discord init
```

**discord image demo**

::: tip
You can also add the Webhook URL by running the following command
:::

You can also add the Webhook URL by running the following command:

```sh
x discord --cfg webhook=<webhook_URL>
```

## Send Simple Text Messages

After completing the initialization configuration, you can easily send messages to the Discord channel by specifying the message content.

```sh
x discord send --text "x-cmd new version released successfully!"
```

**discord image demo**

## Send Embedded Messages (Card)

Discord supports richer message types, such as embedded messages (Card), which can include titles, descriptions, images, fields, and other information.

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "New Version Released!" \
  --description "x-cmd new version v1.0.0 released successfully!" \
  --url "https://x-cmd.com" \
  --color 16711680  # Red
```

**discord image demo**

## Send Files

You can use the `--file` parameter to send local files to the Discord channel.

```sh
x discord send --file --file_path ./my_image.png
```

**discord image demo**

## Send Messages Using Different Group Bots

`x discord` can choose different group bots to send messages as needed.

### Use `--webhook` Parameter

If you want to temporarily use another group bot's Webhook URL, you can use the `--webhook` parameter.

```sh
x discord send --text --webhook <webhook> "A test"
```

**discord image demo**

### Use Configuration File Profile

::: tip
Manage different Discord bots through configuration files
:::

You can also manage different Discord bots through configuration files.
First, create a Profile named `mybot` and save the specified `<webhook>` to this Profile:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

Then, you can send messages using the Webhook URL configured in the `mybot` Profile:

```sh
# `:` prefix is used to specify the Profile to use
x discord :mybot send --text "A test"
```

**discord image demo**

Through this method, you can quickly switch to other bots without modifying the global configuration.
