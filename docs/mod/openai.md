---
url: /mod/openai.md
---
# x openai

Integrate OpenAI API to provide powerful AI capabilities, including ChatGPT conversations, text generation, image creation, speech conversion, and more


::: tip
- Get OpenAI apikey: https://platform.openai.com/api-keys
- Quick init config: Run `x openai init` in interactive mode; the configuration will be saved locally
- Directly add API key: Run `x openai --cfg apikey=<apikey>`
:::


## Examples

Generate Git commit messages using OpenAI

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

Translate file content to Chinese using OpenAI

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Translate file content to Chinese

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Generate a dog image

```sh
x openai image create --prompt "a dog"
```

Text to speech

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## Introduction



The openai module is a command-line tool developed by x-cmd for interacting with OpenAI's models.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai init](/mod/openai/init.md) | Interactively initialize configuration |
| [x openai --cfg](/mod/openai/--cfg.md) | Manage configuration items such as API key, default proxy, and more |
| [x openai --cur](/mod/openai/--cur.md) | Manage current session default values |
| [x openai chat](/mod/openai/chat.md) | Chat with OpenAI |
| [x openai audio](/mod/openai/audio.md) | Convert speech to text and text to speech |
| [x openai image](/mod/openai/image.md) | Generate images |
| [x openai finetuning](/mod/openai/finetuning.md) | Fine-tuning management |
| [x openai embedding](/mod/openai/embedding.md) | Text vectorization |
| [x openai model](/mod/openai/model.md) | Retrieve model information |
