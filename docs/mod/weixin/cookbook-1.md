---
url: /mod/weixin/cookbook-1.md
---

# x weixin - WeChat ClawBot Integration

For developers, the most willpower-eroding moments aren't fixing bugs—it's waiting.

Waiting for an Agent to finish tasks, for a several-hundred-GB database migration to complete, for a painfully slow build to package. Constantly checking, afraid the process will error out midway.
If you're running multiple experiments at the same time, the worst part is flipping between dozens of tabs to check progress.

`x weixin` is designed for Agents and automation workflows. When your Agents or automated operations finish tasks, push execution reports, generated charts, or even exception screenshots directly to your WeChat.

![x weixin send](/image/mod/weixin_send.1.webp)

## Typical Scenarios

When your Claude Code, Codex, or other Agents finish tasks, send a WeChat notification to yourself—no more staring at the screen.

```bash
# Notify on successful task execution
x weixin send --text "✅ Task completed"
```

Integrate with CI/CD pipelines for real-time code deployment and test result push notifications—more efficient team collaboration.

```bash
# Notify on successful deployment
x weixin send --text "🚀 Project deployed successfully, version: v1.2.3"
```

## Initial Setup

Before using `x weixin`, you need to authorize the bot account.
Run the following command and scan the QR code with WeChat.

```sh
x weixin login
```

After successful login, credentials are automatically saved locally—no need to log in again for subsequent uses.

![x weixin login](/image/mod/weixin_login.webp)

## Sending Multimedia Messages

Beyond text, `x weixin` supports sending images, files, and videos.

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## Message Listening: Enable Automated Interactions

`x weixin` also implements message listening. Through long polling, you can receive messages sent to the bot in real-time, enabling various automated interactions.

```sh
x weixin listen poll
```

Once you start message listening, the bot continuously monitors incoming messages. Based on the message content, you can write scripts to implement auto-replies, trigger other operations, and more.

![x weixin send](/image/mod/weixin_send.2.webp)

## Explore More

`x weixin` offers additional useful features:

::::ul
:::li Configuration Management (`--cfg`)
Manage bot configuration including tokens, default parameters, and more
:::

:::li Profile Management (`--cur`)
Create separate configuration profiles for different use cases
:::

:::li Quick Send (`send`)
`x weixin send` is a shorthand for `x weixin bot send`
:::
::::
