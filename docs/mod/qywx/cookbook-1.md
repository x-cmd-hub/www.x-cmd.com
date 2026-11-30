---
url: /mod/qywx/cookbook-1.md
---

# x qywx - Send Messages via Group Bot

## Initial Configuration: Setting Up Webhook URL

To start sending messages via group bots, you first need to obtain a Webhook URL. Follow these steps:

::::ul
:::li Add Bot
In your WeCom group chat, click the "..." button in the upper right corner
:::

:::li Choose Add Group Bot
Select "Add Group Bot"
:::

:::li Get Webhook URL
After successful creation, you can find the webhook URL on the bot's details page
:::
::::

After obtaining the Webhook URL, use the `init` command and paste the webhook URL at the specified location to quickly complete the initial configuration.

```sh
x qywx init
```

![x qywx init](/image/mod/qywx.init.webp)

::: tip
You can also add the Webhook URL by running the following command
:::

Alternatively, you can add the Webhook URL by running:

```sh
x qywx --cfg webhook=<webhook_URL>
```

## Send Simple Text Messages

After completing the initial configuration, you can easily send messages to the group chat by specifying the message type and content.

```sh
x qywx send --text "x-cmd new version released successfully"
```

![x qywx send --text](/image/mod/qywx.1_1.webp)
![text](/image/mod/qywx.1_2.webp)

## Send Markdown Messages

If you want to send messages in a more formatted way, you can use Markdown format.

```sh
x qywx send --markdown '## ✅  x-cmd new version v1.0.0 released successfully <@all>
Users who have installed **x-cmd**, quickly upgrade using `x upgrade`!
>Website: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/image/mod/qywx.2_1.webp)
![markdown](/image/mod/qywx.2_2.webp)

## Send Rich Text Messages

If you want to send rich text messages containing images and links, use the following command:

```sh
x qywx send --richtext \
   --title "Demo of qywx"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "Welcome to x-cmd's website for details."
```

![x qywx send --richtext](/image/mod/qywx.3_1.webp)
![richtext](/image/mod/qywx.3_2.webp)

## Use Different Group Bots to Send Messages

`x qywx` can send messages using different group bots as needed.

### Using `--webhook` Parameter

If you want to temporarily use another group bot's Webhook URL, you can use the `--webhook` parameter.

```sh
x qywx send --text --webhook <webhook> "A test"
```

![x qywx send --webhook](/image/mod/qywx.4_1.webp)

### Using Configuration Profile

Additionally, you can manage different group bots through configuration profiles.
First, create a Profile named xbot and save the specified `<webhook>` to this Profile:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

Then, you can send messages using the Webhook URL configured in the `xbot` Profile:

```sh
# `:` prefix is used to specify which Profile to use
x qywx :xbot send --text "A test"
```

![x qywx :xbot](/image/mod/qywx.5_1.webp)
![xbot](/image/mod/qywx.5_2.webp)

This way, you can quickly switch to other bots without modifying global configuration.
