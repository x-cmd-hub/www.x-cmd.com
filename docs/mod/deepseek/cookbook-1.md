---
url: /mod/deepseek/cookbook-1.md
---

# x deepseek - Integrate DeepSeek AI Service in Command Line

## Get DeepSeek API KEY

For new users, `DeepSeek` provides a free API quota worth `10` RMB for you to experience its AI service.

::: tip
After registering and logging into your DeepSeek account, you can get the API Key at https://platform.deepseek.com/api_keys
:::

After registering and logging into your `DeepSeek` account, you can get the `DeepSeek API Key` at [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys).

The steps to obtain it are as follows:

::::ol
:::li Visit the API Keys page
Visit the [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) webpage
:::

:::li Create a new API Key
Click the `API keys` option in the left menu -> Click the `Create new API key` button
![deepseek.api_key_1.webp](/image/mod/deepseek.api_key_1.webp)
:::

:::li Fill in the name and create
Fill in the `Name` in the popup form -> Click the `Create API key` button
![deepseek.api_key_2.webp](/image/mod/deepseek.api_key_2.webp)
:::

:::li Copy the API Key
After successful creation, click the `Copy` button to copy the `API keys` to the clipboard
![deepseek.api_key_3.webp](/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
Please keep your API Key safe and avoid leaking it.
:::

## Initialize x-cmd deepseek Configuration

`x-cmd` provides convenient commands to configure the `DeepSeek` service and access `DeepSeek`'s `AI` features directly from the command line.

Run the following command to quickly complete the configuration:

```sh
x deepseek init
```

![init.webp](/image/mod/deepseek.init.webp)

After running this command, you will see a TUI configuration interface. In this interface, you only need to paste the obtained `DeepSeek API Key` into the designated position, then move to `execute` and press Enter to complete the initialization configuration.

## Use DeepSeek AI Service

`x-cmd` provides the `@ds` command to use `DeepSeek`'s `AI` service in the command line.

::::ul
:::li Get instant help and answers
```sh
@ds "One command: change file owner"
```
![deepseek.chat_1](/image/mod/deepseek.chat_1.en.webp)
:::

:::li Interpret code files
```sh
@ds -f ./code.py "Check if the code has potential issues"
```
![deepseek.chat_2](/image/mod/deepseek.chat_2.en.webp)
:::

:::li Analyze command execution results
```sh
jq --help | @ds
jq --help | @ds "How to extract values of specific fields from JSON files"
```
![deepseek.chat_3](/image/mod/deepseek.chat_3.en.webp)
:::
::::

You can integrate `DeepSeek AI` into your workflow through the above methods, so you can use `DeepSeek AI` anytime, anywhere during development work.

---

[More] If you want to learn more about the deepseek module, please visit x-cmd official website - x-cmd.com/mod/deepseek
